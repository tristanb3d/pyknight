import tkinter as tk
import math
import time
import random
import subprocess
import sys
import platform

# Audio system detection - ONLY STANDARD LIBRARIES
AUDIO_SYSTEM = None
AUDIO_AVAILABLE = False

# Try Windows built-in audio first
try:
    import winsound
    AUDIO_SYSTEM = "winsound"
    AUDIO_AVAILABLE = True
    print("Using Windows winsound")
except ImportError:
    pass

# Try system beep for Unix-like systems
if not AUDIO_AVAILABLE:
    try:
        if platform.system() in ['Linux', 'Darwin']:  # Linux or macOS
            AUDIO_SYSTEM = "system_bell"
            AUDIO_AVAILABLE = True
            print("Using system bell")
    except:
        pass

# Fallback: No audio
if not AUDIO_AVAILABLE:
    AUDIO_SYSTEM = "none"
    print("No audio system available - running silent")

# CONTROLLER SUPPORT - Optional pygame with graceful fallback
CONTROLLER_AVAILABLE = False
pygame = None

def init_controller_support():
    """Initialize controller support with graceful fallback"""
    global CONTROLLER_AVAILABLE, pygame
    try:
        import pygame as pg
        
        # Initialize pygame for joystick only
        if not pg.get_init():
            pg.init()
        pg.joystick.init()
        
        # Store pygame reference
        pygame = pg
        CONTROLLER_AVAILABLE = True
        
        controller_count = pg.joystick.get_count()
        print(f"✅ Controllers: {controller_count} detected")
        return True
        
    except ImportError:
        print("⚠️ pygame not found - controller support disabled")
        print("   Install with: pip install pygame")
        CONTROLLER_AVAILABLE = False
        return False
    except Exception as e:
        print(f"❌ Controllers: Failed to initialize - {e}")
        CONTROLLER_AVAILABLE = False
        return False

# Initialize controller support
init_controller_support()


class Vector3:
    def __init__(self, x=0, y=0, z=0):
        self.x = x
        self.y = y
        self.z = z

    def __add__(self, other):
        return Vector3(self.x + other.x, self.y + other.y, self.z + other.z)

    def __sub__(self, other):
        return Vector3(self.x - other.x, self.y - other.y, self.z - other.z)

    def __mul__(self, scalar):
        return Vector3(self.x * scalar, self.y * scalar, self.z * scalar)

    def length(self):
        return math.sqrt(self.x**2 + self.y**2 + self.z**2)

    def normalize(self):
        l = self.length()
        if l > 0:
            return Vector3(self.x / l, self.y / l, self.z / l)
        return Vector3(0, 0, 0)

    def dot(self, other):
        return self.x * other.x + self.y * other.y + self.z * other.z


class AudioManager:
    def __init__(self):
        self.muted = False
        self.audio_system = AUDIO_SYSTEM
        
        # Sound frequencies and durations for different events
        self.sounds = {
            # Player sounds
            'player_attack': (400, 30),      
            'player_block': (800, 20),       
            'player_hit_enemy': (600, 24),   
            'player_take_damage': (200, 40), 
            'player_victory': (523, 100),    
            'player_defeat': (147, 160),     
            
            # Enemy/AI sounds
            'enemy_attack': (350, 24),       
            'enemy_block': (750, 16),        
            'enemy_hit_player': (550, 20),   
            'enemy_take_damage': (180, 30),  
        }

    def play_sound(self, sound_type):
        if self.muted or not AUDIO_AVAILABLE or sound_type not in self.sounds:
            return
            
        freq, duration = self.sounds[sound_type]
        
        try:
            if self.audio_system == "winsound":
                winsound.Beep(freq, duration)
            elif self.audio_system == "system_bell":
                # Use system bell on Unix-like systems
                print("\a", end="", flush=True)  # ASCII bell character
        except Exception as e:
            print(f"Audio error: {e}")

    def toggle_mute(self):
        self.muted = not self.muted
        return self.muted


class Character:
    def __init__(self, pos, color, is_player=True, flying_enabled=True, difficulty="normal", player_id=1):
        self.pos = pos
        self.color = color
        self.is_player = is_player
        self.player_id = player_id
        self.health = 5
        self.max_health = 5

        # States
        self.state = "idle"
        self.state_timer = 0
        self.attack_cooldown = 0
        self.block_cooldown = 0
        
        # Add sword flash timer for blocked attacks
        self.sword_flash_timer = 0
        
        # Flying mechanics
        self.flying_enabled = flying_enabled
        self.flying = flying_enabled
        self.fall_timer = 0

        # Movement
        self.velocity = Vector3(0, 0, 0)
        self.facing = Vector3(1, 0, 0) if player_id == 1 else Vector3(-1, 0, 0)
        self.locked_facing = None
        self.move_speed = 8.0

        # Combat
        self.attack_range = 5.5
        self.body_radius = 1.0
        self.hit_connected = False
        self.damage_flash_timer = 0
        self.block_flash_timer = 0
        
        self.attack_collision_radius = 3.0
        self.weapon_reach = 4.0

        # Attack state tracking
        self.attack_pressed = False
        self.block_pressed = False

        # AI specific with difficulty scaling
        if not is_player:
            self.ai_decision_timer = 0
            self.ai_state = "approach"
            self.ai_retreat_timer = 0
            self.ai_strafe_direction = 1
            self.ai_strafe_speed = 2.0
            self.ai_target_angle = 0
            
            difficulty_settings = {
                "very_easy": {"aggression": 0.3, "decision_speed": (0.8, 1.5), "attack_chance": 0.2, "block_chance": 0.3},
                "easy": {"aggression": 0.5, "decision_speed": (0.6, 1.2), "attack_chance": 0.3, "block_chance": 0.4},
                "normal": {"aggression": 0.8, "decision_speed": (0.3, 0.7), "attack_chance": 0.6, "block_chance": 0.7},
                "hard": {"aggression": 0.9, "decision_speed": (0.2, 0.5), "attack_chance": 0.8, "block_chance": 0.8},
                "very_hard": {"aggression": 0.95, "decision_speed": (0.1, 0.3), "attack_chance": 0.9, "block_chance": 0.9}
            }
            
            settings = difficulty_settings.get(difficulty, difficulty_settings["normal"])
            self.ai_aggression = settings["aggression"]
            self.ai_decision_speed = settings["decision_speed"]
            self.ai_attack_chance = settings["attack_chance"]
            self.ai_block_chance = settings["block_chance"]

    def update(self, dt, opponent, keys_pressed=None, audio_manager=None, game_mode="flying"):
        # Update timers
        if self.state_timer > 0:
            self.state_timer -= dt
            if self.state_timer <= 0:
                if self.state in ["attacking", "blocking", "knockback", "damaged"]:
                    self.state = "idle"
                    self.hit_connected = False
                    self.locked_facing = None

        self.attack_cooldown = max(0, self.attack_cooldown - dt)
        self.block_cooldown = max(0, self.block_cooldown - dt)
        self.damage_flash_timer = max(0, self.damage_flash_timer - dt)
        self.block_flash_timer = max(0, self.block_flash_timer - dt)
        self.sword_flash_timer = max(0, self.sword_flash_timer - dt)
        
        # Falling mechanics
        if self.state == "falling" and self.flying_enabled:
            self.fall_timer += dt
            self.pos.y -= 20.0 * dt
            if self.pos.y <= -3:
                self.pos.y = -3
                self.state = "idle"
                self.flying = True
                self.fall_timer = 0

        # Movement / knockback / falling
        if self.state == "knockback":
            self.pos = self.pos + self.velocity * dt
            self.velocity = self.velocity * 0.85
        elif self.state != "falling":
            if self.is_player and keys_pressed is not None:
                self.handle_player_input(keys_pressed, dt, opponent, audio_manager, game_mode)
            elif not self.is_player:
                self.handle_ai(dt, opponent, audio_manager)

        # Tight boundaries to prevent moving too far toward bottom
        self.pos.x = max(-14, min(14, self.pos.x))
        self.pos.z = max(-10, min(10, self.pos.z))
        if self.flying_enabled:
            self.pos.y = max(-3, min(12, self.pos.y))
        else:
            self.pos.y = -3

        # Attack hit detection
        if self.state == "attacking" and not self.hit_connected:
            self.check_attack_hit(opponent, audio_manager, game_mode)

    def handle_player_input(self, keys, dt, opponent, audio_manager, game_mode):
        # MULTIPLAYER: Different control schemes for Player 1 and Player 2
        if self.player_id == 1:
            block_keys = {'shift_l', 'shift_r', 'g'}
            attack_keys = {'space', 'f', 'backslash'}
            move_keys = {'w': (0, 0, 1), 's': (0, 0, -1), 'a': (-1, 0, 0), 'd': (1, 0, 0)}
            up_keys = {'q'}
            down_keys = {'e'}
        else:
            block_keys = {'l'}
            attack_keys = {'k'}
            move_keys = {'up': (0, 0, 1), 'down': (0, 0, -1), 'left': (-1, 0, 0), 'right': (1, 0, 0)}
            up_keys = {'i'}
            down_keys = {'o'}
        
        # Check for blocking first
        is_blocking_input = any(key in keys for key in block_keys)
        
        if is_blocking_input and not self.block_pressed and self.block_cooldown <= 0 and self.state == "idle":
            self.start_block(audio_manager)
            self.block_pressed = True
        elif not is_blocking_input:
            self.block_pressed = False

        # Allow slow movement during attacking/blocking at 25% speed
        if self.state not in ["knockback", "falling"]:
            move_vec = Vector3(0, 0, 0)
            
            # Check movement keys based on player
            for key, direction in move_keys.items():
                if key in keys:
                    if game_mode == "ground":
                        # 4-directional only - prioritize one direction
                        move_vec = Vector3(direction[0], 0, direction[2])
                        break  # Take only first pressed key for 4-directional
                    else:
                        # 8-directional for flying mode
                        move_vec.x += direction[0]
                        move_vec.z += direction[2]

            # Vertical movement (Y axis) - only if flying enabled
            if self.flying_enabled and self.flying:
                if any(key in keys for key in up_keys):  # Fly up
                    move_vec.y += 1
                if any(key in keys for key in down_keys):  # Fly down
                    move_vec.y -= 1

            if move_vec.length() > 0:
                move_vec = move_vec.normalize()
                base_speed = self.move_speed * 1.2 if self.flying else self.move_speed
                
                # Reduce speed to 25% during attacking/blocking
                if self.state in ["attacking", "blocking"]:
                    speed = base_speed * 0.25  # 25% speed during combat actions
                else:
                    speed = base_speed  # Full speed when idle
                    
                new_pos = self.pos + move_vec * speed * dt
                if not self.would_collide(new_pos, opponent):
                    self.pos = new_pos
                    
                    # Update facing direction only if not locked
                    if self.locked_facing is None:
                        horizontal_move = Vector3(move_vec.x, 0, move_vec.z)
                        if horizontal_move.length() > 0:
                            self.facing = horizontal_move.normalize()

        # Combat actions - attack
        is_attacking_input = any(key in keys for key in attack_keys)
        
        if is_attacking_input and not self.attack_pressed and self.attack_cooldown <= 0 and self.state == "idle":
            self.start_attack(audio_manager)
            self.attack_pressed = True
        elif not is_attacking_input:
            self.attack_pressed = False

    def handle_ai(self, dt, opponent, audio_manager):
        self.ai_decision_timer -= dt
        self.ai_retreat_timer = max(0, self.ai_retreat_timer - dt)
        distance = (opponent.pos - self.pos).length()

        if self.ai_decision_timer <= 0:
            self.ai_decision_timer = random.uniform(*self.ai_decision_speed)
            if self.ai_retreat_timer > 0:
                self.ai_state = "retreat"
            elif distance > 6:
                self.ai_state = "approach"
            elif distance < 3 and random.random() < (1.0 - self.ai_aggression):
                self.ai_state = "retreat"
                self.ai_retreat_timer = random.uniform(0.5, 1.0)
            else:
                if random.random() < self.ai_aggression:
                    self.ai_state = "combat"
                else:
                    self.ai_state = "strafe"
                    self.ai_strafe_direction = 1 if random.random() < 0.5 else -1

        base_speed = self.move_speed * (0.7 + self.ai_aggression * 0.5)
        
        if self.state in ["attacking", "blocking"]:
            return
            
        speed = base_speed
        update_facing = self.locked_facing is None

        if self.ai_state == "approach":
            direction = (opponent.pos - self.pos).normalize()
            
            if not self.flying_enabled:
                direction = Vector3(direction.x, 0, direction.z).normalize()
            
            new_pos = self.pos + direction * speed * dt
            if not self.would_collide(new_pos, opponent):
                self.pos = new_pos
                if self.state == "idle" and update_facing:
                    horizontal_dir = Vector3(direction.x, 0, direction.z).normalize()
                    if horizontal_dir.length() > 0:
                        self.facing = horizontal_dir

        elif self.ai_state == "retreat":
            direction = (self.pos - opponent.pos).normalize()
            
            if not self.flying_enabled:
                direction = Vector3(direction.x, 0, direction.z).normalize()
            else:
                direction.y = random.uniform(-0.3, 0.3)
            
            self.pos = self.pos + direction * speed * dt
            if self.state == "idle" and update_facing:
                horizontal_dir = Vector3(-direction.x, 0, -direction.z).normalize()
                if horizontal_dir.length() > 0:
                    self.facing = horizontal_dir

        elif self.ai_state == "combat":
            if self.state == "idle" and update_facing:
                to_opponent = (opponent.pos - self.pos).normalize()
                self.facing = Vector3(to_opponent.x, 0, to_opponent.z).normalize()
            if distance <= self.attack_range:
                to_player = (opponent.pos - self.pos).normalize()
                player_facing = opponent.facing
                behind_dot = to_player.dot(player_facing)
                is_behind_player = behind_dot > 0.5
                
                attack_multiplier = 1.5 if is_behind_player else 1.0
                
                if opponent.state == "attacking" and random.random() < self.ai_block_chance and self.block_cooldown <= 0 and self.state == "idle":
                    self.start_block(audio_manager)
                elif self.attack_cooldown <= 0 and random.random() < (self.ai_attack_chance * attack_multiplier) and self.state == "idle":
                    self.start_attack(audio_manager)
                elif self.block_cooldown <= 0 and random.random() < (self.ai_block_chance * 0.3) and self.state == "idle":
                    self.start_block(audio_manager)

    def would_collide(self, new_pos, opponent):
        """Better 3D collision detection"""
        distance = (new_pos - opponent.pos).length()
        
        my_radius = self.body_radius
        opp_radius = opponent.body_radius
        
        if self.state in ["attacking", "blocking"]:
            my_radius = self.attack_collision_radius
        if opponent.state in ["attacking", "blocking"]:
            opp_radius = opponent.attack_collision_radius
            
        if self.state == "attacking":
            weapon_facing = self.locked_facing if self.locked_facing else self.facing
            to_new_pos = (new_pos - self.pos).normalize()
            weapon_dot = weapon_facing.dot(to_new_pos)
            if weapon_dot > 0.1:
                my_radius += self.weapon_reach
                
        if opponent.state == "attacking":
            opp_weapon_facing = opponent.locked_facing if opponent.locked_facing else opponent.facing
            to_us = (new_pos - opponent.pos).normalize()
            opp_weapon_dot = opp_weapon_facing.dot(to_us)
            if opp_weapon_dot > 0.1:
                opp_radius += opponent.weapon_reach
        
        return distance < (my_radius + opp_radius) * 1.1

    def start_attack(self, audio_manager):
        self.state = "attacking"
        self.state_timer = 1.1
        self.attack_cooldown = 1.2
        self.hit_connected = False
        self.locked_facing = self.facing
        
        if audio_manager:
            if self.is_player:
                audio_manager.play_sound('player_attack')
            else:
                audio_manager.play_sound('enemy_attack')

    def start_block(self, audio_manager):
        self.state = "blocking"
        self.state_timer = 1.0
        self.block_cooldown = 1.2
        self.locked_facing = self.facing
        
        if audio_manager:
            if self.is_player:
                audio_manager.play_sound('player_block')
            else:
                audio_manager.play_sound('enemy_block')

    def check_attack_hit(self, opponent, audio_manager, game_mode):
        distance = (opponent.pos - self.pos).length()
        attack_facing = self.locked_facing if self.locked_facing else self.facing
        to_target = (opponent.pos - self.pos).normalize()
        facing_dot = attack_facing.dot(to_target)

        if distance <= self.attack_range and facing_dot > 0.5:
            self.hit_connected = True

            if opponent.state == "blocking":
                block_facing = opponent.locked_facing if opponent.locked_facing else opponent.facing
                to_attacker = (self.pos - opponent.pos).normalize()
                block_dot = block_facing.dot(to_attacker)
                
                if game_mode == "ground":
                    block_threshold = 0.4
                else:
                    block_threshold = -0.2
                
                if block_dot > block_threshold:
                    opponent.block_flash_timer = 0.5
                    knockback_force = 35
                    self.apply_knockback((self.pos - opponent.pos).normalize(), knockback_force)
                    self.state = "knockback"
                    self.state_timer = 1.2
                    # Add sword flash when blocked
                    self.sword_flash_timer = 0.3
                    if audio_manager:
                        if opponent.is_player:
                            audio_manager.play_sound('player_block')
                        else:
                            audio_manager.play_sound('enemy_block')
                    return

            opponent.take_damage((opponent.pos - self.pos).normalize(), audio_manager)
            
            if audio_manager:
                if self.is_player:
                    audio_manager.play_sound('player_hit_enemy')
                else:
                    audio_manager.play_sound('enemy_hit_player')

    def take_damage(self, knockback_dir, audio_manager):
        self.health -= 1
        self.state = "damaged"
        self.state_timer = 0.3
        self.damage_flash_timer = 0.8
        
        if self.flying_enabled and self.pos.y > -3:
            self.flying = False
            self.state = "falling"
            self.velocity = Vector3(knockback_dir.x * 12, -20, knockback_dir.z * 12)
        else:
            self.apply_knockback(knockback_dir, 30)
        
        if audio_manager:
            if self.is_player:
                audio_manager.play_sound('player_take_damage')
            else:
                audio_manager.play_sound('enemy_take_damage')

    def apply_knockback(self, direction, force):
        self.velocity = direction * force
        self.state = "knockback"
        if force > 25:
            self.state_timer = 1.0
        else:
            self.state_timer = 0.6

    def get_display_color(self):
        if self.damage_flash_timer > 0 and int(self.damage_flash_timer * 10) % 2:
            return "#808080"
        return self.color

    def get_facing_direction(self):
        facing = self.locked_facing if self.locked_facing else self.facing
        if abs(facing.x) > abs(facing.z):
            return "right" if facing.x > 0 else "left"
        else:
            return "forward" if facing.z > 0 else "backward"


class Game3D:
    def __init__(self):
        self.root = tk.Tk()
        self.root.title("3D Knight Combat - Touch + Controller Support")
        
        # Responsive window sizing
        self.get_screen_size()
        self.setup_window()
        
        self.root.configure(bg='black')

        # Responsive canvas
        self.canvas = tk.Canvas(self.root, width=self.canvas_width, height=self.canvas_height, bg='black')
        self.canvas.pack(fill=tk.BOTH, expand=True)

        # Audio
        self.audio_manager = AudioManager()

        # Game states
        self.game_state = "main_menu"
        self.game_mode = None
        self.multiplayer = False
        self.difficulty = "normal"
        self.difficulty_names = ["Very Easy", "Easy", "Normal", "Hard", "Very Hard"]
        self.difficulty_keys = ["very_easy", "easy", "normal", "hard", "very_hard"]
        
        # Menu system
        self.show_popup = False
        self.game_paused = False
        self.popup_selected = 0
        self.popup_buttons = {}
        self.prev_menu_keys = set()
        
        # Camera positioning - moved further back and higher
        self.camera_pos = Vector3(0, 15, -45)
        self.camera_angle = 0
        self.camera_fov = 500

        # Entities
        self.player = None
        self.enemy = None

        # INPUT TRACKING
        self.keys_pressed = set()
        self.keyboard_keys = set()
        self.controller_keys = set()
        self.controller2_keys = set()
        self.touch_keys = set()
        
        self.wins = 0
        self.losses = 0
        
        # UI elements
        self.menu_buttons = {}
        self.selected_button = 0
        self.sound_button_id = None
        self.menu_button_id = None

        # Controller support
        self.controllers = []
        self.controller_debug = False
        self.controller_state = {}
        if CONTROLLER_AVAILABLE:
            self.init_controllers()

        # Touch controls
        self.touch_controls = {}
        self.touch_active = {}

        # Timing
        self.last_time = time.time()
        self.running = True

        # Bindings
        self.root.bind("<KeyPress>", self.key_press)
        self.root.bind("<KeyRelease>", self.key_release)
        self.root.protocol("WM_DELETE_WINDOW", self.on_close)
        
        # Window resize handling
        self.root.bind("<Configure>", self.on_window_resize)
        
        # Mouse/touch bindings
        self.canvas.bind("<Button-1>", self.on_left_click)
        self.canvas.bind("<Button-3>", self.on_right_click)
        self.canvas.bind("<B1-Motion>", self.on_touch_move)
        self.canvas.bind("<ButtonRelease-1>", self.on_touch_end)
        self.canvas.bind("<Motion>", self.on_mouse_move)

        self.game_loop()

    def get_screen_size(self):
        """Get screen size for responsive design"""
        # Get screen dimensions
        screen_width = self.root.winfo_screenwidth()
        screen_height = self.root.winfo_screenheight()
        
        # Calculate appropriate window size (80% of screen, but with limits)
        self.window_width = min(max(800, int(screen_width * 0.8)), 1400)
        self.window_height = min(max(600, int(screen_height * 0.8)), 1050)
        
        # Canvas size matches window
        self.canvas_width = self.window_width
        self.canvas_height = self.window_height
        
        # Scale factor for UI elements
        self.ui_scale = min(self.window_width / 800, self.window_height / 600)

    def setup_window(self):
        """Setup responsive window"""
        # Center window on screen
        screen_width = self.root.winfo_screenwidth()
        screen_height = self.root.winfo_screenheight()
        x = (screen_width - self.window_width) // 2
        y = (screen_height - self.window_height) // 2
        
        self.root.geometry(f"{self.window_width}x{self.window_height}+{x}+{y}")
        
        # Make window resizable
        self.root.resizable(True, True)
        self.root.minsize(600, 450)

    def on_window_resize(self, event):
        """Handle window resize events"""
        if event.widget == self.root:
            self.canvas_width = event.width
            self.canvas_height = event.height
            self.ui_scale = min(event.width / 800, event.height / 600)

    def init_controllers(self):
        """Initialize controller support"""
        try:
            if not CONTROLLER_AVAILABLE:
                return
                
            pygame.joystick.quit()
            pygame.joystick.init()
            
            count = pygame.joystick.get_count()
            self.controllers = []
            self.controller_state = {}
            
            for i in range(count):
                try:
                    controller = pygame.joystick.Joystick(i)
                    controller.init()
                    self.controllers.append(controller)
                    self.controller_state[i] = {'buttons': {}, 'prev_buttons': {}}
                    print(f"✅ Controller {i}: {controller.get_name()}")
                except Exception as e:
                    print(f"❌ Controller {i} failed: {e}")
            
            if len(self.controllers) > 0:
                print(f"🎮 {len(self.controllers)} controller(s) ready!")
            else:
                print("❌ No working controllers")
                
        except Exception as e:
            print(f"❌ Controller init error: {e}")
            self.controllers = []

    def merge_input_sources(self):
        """Merge all input sources"""
        self.keys_pressed = self.keyboard_keys | self.controller_keys | self.touch_keys

    def get_player_input(self, player_id):
        """Get input for specific player in multiplayer"""
        if player_id == 1:
            return self.keyboard_keys | self.controller_keys | self.touch_keys
        else:
            return self.keyboard_keys | self.controller2_keys

    def read_controller_input(self):
        """Read controller input with proper scaling"""
        if not CONTROLLER_AVAILABLE or not self.controllers:
            return
        
        self.controller_keys.clear()
        self.controller2_keys.clear()
        
        try:
            pygame.event.pump()
            
            for i, controller in enumerate(self.controllers):
                if not controller.get_init():
                    continue
                
                current_controller_keys = self.controller_keys if i == 0 else self.controller2_keys
                state = self.controller_state[i]
                
                # LEFT STICK: Movement
                if controller.get_numaxes() > 1:
                    x_axis = controller.get_axis(0)
                    y_axis = controller.get_axis(1)
                    
                    if x_axis < -0.3:
                        if i == 0:
                            current_controller_keys.add('a')
                        else:
                            current_controller_keys.add('left')
                    elif x_axis > 0.3:
                        if i == 0:
                            current_controller_keys.add('d')
                        else:
                            current_controller_keys.add('right')
                    
                    if y_axis < -0.3:
                        if i == 0:
                            current_controller_keys.add('w')
                        else:
                            current_controller_keys.add('up')
                    elif y_axis > 0.3:
                        if i == 0:
                            current_controller_keys.add('s')
                        else:
                            current_controller_keys.add('down')
                
                # RIGHT STICK: Flying
                if self.game_mode == "flying" and controller.get_numaxes() > 3:
                    right_y_axis = controller.get_axis(3)
                    
                    if right_y_axis < -0.3:
                        if i == 0:
                            current_controller_keys.add('q')
                        else:
                            current_controller_keys.add('i')
                    elif right_y_axis > 0.3:
                        if i == 0:
                            current_controller_keys.add('e')
                        else:
                            current_controller_keys.add('o')
                
                # D-pad
                if controller.get_numhats() > 0:
                    hat = controller.get_hat(0)
                    if i == 0:
                        if hat[0] == -1:
                            current_controller_keys.add('a')
                            current_controller_keys.add('left')
                        elif hat[0] == 1:
                            current_controller_keys.add('d')
                            current_controller_keys.add('right')
                        if hat[1] == 1:
                            current_controller_keys.add('w')
                            current_controller_keys.add('up')
                        elif hat[1] == -1:
                            current_controller_keys.add('s')
                            current_controller_keys.add('down')
                    else:
                        if hat[0] == -1:
                            current_controller_keys.add('left')
                        elif hat[0] == 1:
                            current_controller_keys.add('right')
                        if hat[1] == 1:
                            current_controller_keys.add('up')
                        elif hat[1] == -1:
                            current_controller_keys.add('down')
                
                # Buttons
                for btn_idx in range(controller.get_numbuttons()):
                    current_state = controller.get_button(btn_idx)
                    prev_state = state['prev_buttons'].get(btn_idx, False)
                    
                    if current_state and not prev_state:
                        if btn_idx == 0:  # A button
                            if i == 0:
                                current_controller_keys.add('return')
                        elif btn_idx == 1:  # B button
                            if i == 0:
                                current_controller_keys.add('escape')
                        elif btn_idx in [7, 9, 6, 8]:  # Start button
                            if i == 0 and self.game_state == "playing":
                                self.toggle_pause_menu()
                    
                    if current_state:
                        if btn_idx == 0:  # A button - ATTACK
                            if i == 0:
                                current_controller_keys.add('space')
                            else:
                                current_controller_keys.add('k')
                        elif btn_idx == 1:  # B button - BLOCK
                            if i == 0:
                                current_controller_keys.add('g')
                            else:
                                current_controller_keys.add('l')
                        elif btn_idx == 4:  # L1 - FLY DOWN
                            if self.game_mode == "flying":
                                if i == 0:
                                    current_controller_keys.add('e')
                                else:
                                    current_controller_keys.add('o')
                        elif btn_idx == 5:  # R1 - FLY UP
                            if self.game_mode == "flying":
                                if i == 0:
                                    current_controller_keys.add('q')
                                else:
                                    current_controller_keys.add('i')
                    
                    state['prev_buttons'][btn_idx] = current_state
                
                # Triggers
                if controller.get_numaxes() > 2:
                    if controller.get_numaxes() > 5:
                        lt_value = controller.get_axis(4) if controller.get_numaxes() > 4 else 0
                        rt_value = controller.get_axis(5) if controller.get_numaxes() > 5 else 0
                    else:
                        trigger_axis = controller.get_axis(2)
                        rt_value = max(0, trigger_axis)
                        lt_value = max(0, -trigger_axis)
                    
                    if rt_value > 0.3:
                        if i == 0:
                            current_controller_keys.add('space')
                        else:
                            current_controller_keys.add('k')
                    if lt_value > 0.3:
                        if i == 0:
                            current_controller_keys.add('g')
                        else:
                            current_controller_keys.add('l')
                    
        except Exception as e:
            if self.controller_debug:
                print(f"Controller read error: {e}")

    def toggle_pause_menu(self):
        """Toggle pause menu"""
        if not self.show_popup:
            self.game_paused = True
            self.show_popup = True
            self.popup_selected = 0
        else:
            self.game_paused = False
            self.show_popup = False

    def handle_menu_navigation(self):
        """Handle menu navigation"""
        nav_keys = set()
        if 'up' in self.keys_pressed or 'w' in self.keys_pressed:
            nav_keys.add('up')
        if 'down' in self.keys_pressed or 's' in self.keys_pressed:
            nav_keys.add('down')
        if 'left' in self.keys_pressed or 'a' in self.keys_pressed:
            nav_keys.add('left')
        if 'right' in self.keys_pressed or 'd' in self.keys_pressed:
            nav_keys.add('right')
        if 'return' in self.keys_pressed:
            nav_keys.add('return')
        if 'escape' in self.keys_pressed:
            nav_keys.add('escape')
        
        new_keys = nav_keys - self.prev_menu_keys
        self.prev_menu_keys = nav_keys.copy()
        
        if self.show_popup:
            if 'up' in new_keys:
                self.popup_selected = (self.popup_selected - 1) % 4
                self.update_popup_highlights()
            elif 'down' in new_keys:
                self.popup_selected = (self.popup_selected + 1) % 4
                self.update_popup_highlights()
            elif 'return' in new_keys:
                popup_actions = ["pause_resume", "difficulty", "main_menu", "quit"]
                self.handle_popup_action(popup_actions[self.popup_selected])
            elif 'escape' in new_keys:
                self.show_popup = False
                self.game_paused = False
            return
        
        if self.game_state in ["main_menu", "game_over"]:
            # Add safety check to prevent division by zero
            if len(self.menu_buttons) > 0:
                if 'up' in new_keys:
                    self.selected_button = (self.selected_button - 1) % len(self.menu_buttons)
                    self.update_button_highlights()
                elif 'down' in new_keys:
                    self.selected_button = (self.selected_button + 1) % len(self.menu_buttons)
                    self.update_button_highlights()
                elif 'return' in new_keys:
                    button_names = list(self.menu_buttons.keys())
                    if button_names:
                        self.handle_button_press(button_names[self.selected_button])

    def create_touch_controls(self):
        """Create scaled touch controls for touchscreen devices"""
        if self.game_state != "playing" or self.multiplayer:
            return
            
        self.touch_controls.clear()
        
        # Scale touch controls based on screen size
        scale = self.ui_scale
        base_size = int(35 * scale)
        
        # D-pad position - scale with screen
        dpad_center_x = int(100 * scale)
        dpad_center_y = self.canvas_height - int(150 * scale)
        
        directions = [
            ('up', 0, -1, 0),           
            ('up_right', 1, -1, 45),    
            ('right', 1, 0, 90),        
            ('down_right', 1, 1, 135),  
            ('down', 0, 1, 180),        
            ('down_left', -1, 1, 225),  
            ('left', -1, 0, 270),       
            ('up_left', -1, -1, 315)    
        ]
        
        for direction, dx, dy, angle in directions:
            x = dpad_center_x + dx * int(55 * scale)
            y = dpad_center_y + dy * int(55 * scale)
            
            self.touch_controls[direction] = self.canvas.create_rectangle(
                x - base_size//2, y - base_size//2,
                x + base_size//2, y + base_size//2,
                fill="white", stipple="gray50", outline="gray", width=2)
        
        # Center square
        center_size = int(15 * scale)
        self.touch_controls['center'] = self.canvas.create_rectangle(
            dpad_center_x - center_size, dpad_center_y - center_size,
            dpad_center_x + center_size, dpad_center_y + center_size,
            fill="", outline="white", width=2)

        # Action buttons - scaled and positioned
        action_x = self.canvas_width - int(150 * scale)
        action_button_size = int(70 * scale)
        
        # Attack button
        attack_y = dpad_center_y - int(80 * scale)
        self.touch_controls['attack'] = self.canvas.create_rectangle(
            action_x - action_button_size//2, attack_y - action_button_size//2,
            action_x + action_button_size//2, attack_y + action_button_size//2,
            fill="", outline="darkred", width=4)
        self.canvas.create_text(action_x, attack_y, text="A",
                                fill="red", font=("Arial", int(28 * scale), "bold"))
        
        # Block button
        block_y = dpad_center_y + int(80 * scale)
        self.touch_controls['block'] = self.canvas.create_rectangle(
            action_x - action_button_size//2, block_y - action_button_size//2,
            action_x + action_button_size//2, block_y + action_button_size//2,
            fill="", outline="darkblue", width=4)
        self.canvas.create_text(action_x, block_y, text="B",
                                fill="blue", font=("Arial", int(28 * scale), "bold"))
        
        # Fly buttons (only in flying mode)
        if self.game_mode == "flying":
            fly_x = self.canvas_width - int(60 * scale)
            fly_button_size = int(60 * scale)
            
            # Fly UP button
            up_y = dpad_center_y - int(120 * scale)
            self.touch_controls['fly_up'] = self.canvas.create_rectangle(
                fly_x - fly_button_size//2, up_y - fly_button_size//2,
                fly_x + fly_button_size//2, up_y + fly_button_size//2,
                fill="", outline="lightgreen", width=4)
            self.canvas.create_text(fly_x, up_y - int(8 * scale), text="↑", 
                                  fill="lightgreen", font=("Arial", int(24 * scale), "bold"))
            self.canvas.create_text(fly_x, up_y + int(12 * scale), text="UP", 
                                  fill="lightgreen", font=("Arial", int(10 * scale), "bold"))
            
            # Fly DOWN button
            down_y = dpad_center_y + int(120 * scale)
            self.touch_controls['fly_down'] = self.canvas.create_rectangle(
                fly_x - fly_button_size//2, down_y - fly_button_size//2,
                fly_x + fly_button_size//2, down_y + fly_button_size//2,
                fill="", outline="orange", width=4)
            self.canvas.create_text(fly_x, down_y - int(8 * scale), text="↓", 
                                  fill="orange", font=("Arial", int(24 * scale), "bold"))
            self.canvas.create_text(fly_x, down_y + int(12 * scale), text="DOWN", 
                                  fill="orange", font=("Arial", int(10 * scale), "bold"))

    def on_left_click(self, event):
        """Left click for attack"""
        if self.game_state == "playing":
            self.touch_keys.add('space')
        self.handle_touch(event.x, event.y, True, is_click=True)

    def on_right_click(self, event):
        """Right click for block"""
        if self.game_state == "playing":
            self.touch_keys.add('g')

    def on_mouse_move(self, event):
        """Update button highlights on mouse hover"""
        if self.show_popup:
            for idx, (button_name, button_id) in enumerate(self.popup_buttons.items()):
                bbox = self.canvas.bbox(button_id)
                if bbox and bbox[0] <= event.x <= bbox[2] and bbox[1] <= event.y <= bbox[3]:
                    self.popup_selected = idx
                    self.update_popup_highlights()
                    break
        elif self.game_state in ["main_menu", "game_over"]:
            for idx, (button_name, button_id) in enumerate(self.menu_buttons.items()):
                bbox = self.canvas.bbox(button_id)
                if bbox and bbox[0] <= event.x <= bbox[2] and bbox[1] <= event.y <= bbox[3]:
                    self.selected_button = idx
                    self.update_button_highlights()
                    break

    def on_touch_move(self, event):
        if self.game_state == "playing":
            self.handle_touch(event.x, event.y, True, is_click=False)

    def on_touch_end(self, event):
        if self.game_state == "playing":
            self.touch_active.clear()
            self.touch_keys.clear()

    def handle_touch(self, x, y, pressed, is_click=False):
        """Handle touch input with proper scaling"""
        if self.show_popup and pressed:
            for button_name, button_id in self.popup_buttons.items():
                bbox = self.canvas.bbox(button_id)
                if bbox and bbox[0] <= x <= bbox[2] and bbox[1] <= y <= bbox[3]:
                    self.handle_popup_action(button_name)
                    return
            self.show_popup = False
            return

        if self.game_state in ["main_menu", "game_over"] and pressed:
            for button_name, button_id in self.menu_buttons.items():
                bbox = self.canvas.bbox(button_id)
                if bbox and bbox[0] <= x <= bbox[2] and bbox[1] <= y <= bbox[3]:
                    self.handle_button_press(button_name)
                    return

        # Check UI buttons
        if self.sound_button_id:
            bbox = self.canvas.bbox(self.sound_button_id)
            if bbox and bbox[0] <= x <= bbox[2] and bbox[1] <= y <= bbox[3]:
                if pressed:
                    self.audio_manager.toggle_mute()
                return

        if self.menu_button_id:
            bbox = self.canvas.bbox(self.menu_button_id)
            if bbox and bbox[0] <= x <= bbox[2] and bbox[1] <= y <= bbox[3]:
                if pressed:
                    self.toggle_pause_menu()
                return

        # Handle game controls during gameplay
        if self.game_state == "playing":
            if pressed:
                self.touch_keys.clear()
            
            # Scale touch detection
            scale = self.ui_scale
            dpad_center_x = int(100 * scale)
            dpad_center_y = self.canvas_height - int(150 * scale)
            
            dx = x - dpad_center_x
            dy = y - dpad_center_y
            distance = (dx * dx + dy * dy) ** 0.5
            
            # Check if touch is in D-pad area
            if distance <= int(120 * scale):
                if pressed and distance > int(20 * scale):
                    import math
                    angle = math.degrees(math.atan2(dy, dx))
                    if angle < 0:
                        angle += 360
                    
                    if self.game_mode == "ground":
                        # 4-directional movement only
                        if 315 <= angle or angle < 45:
                            self.touch_keys.add('d')
                            self.touch_active['move'] = 'd'
                        elif 45 <= angle < 135:
                            self.touch_keys.add('s')
                            self.touch_active['move'] = 's'
                        elif 135 <= angle < 225:
                            self.touch_keys.add('a')
                            self.touch_active['move'] = 'a'
                        elif 225 <= angle < 315:
                            self.touch_keys.add('w')
                            self.touch_active['move'] = 'w'
                    else:
                        # 8-directional movement
                        if 337.5 <= angle or angle < 22.5:
                            self.touch_keys.add('d')
                            self.touch_active['move'] = 'd'
                        elif 22.5 <= angle < 67.5:
                            self.touch_keys.add('d')
                            self.touch_keys.add('s')
                            self.touch_active['move'] = 'ds'
                        elif 67.5 <= angle < 112.5:
                            self.touch_keys.add('s')
                            self.touch_active['move'] = 's'
                        elif 112.5 <= angle < 157.5:
                            self.touch_keys.add('s')
                            self.touch_keys.add('a')
                            self.touch_active['move'] = 'sa'
                        elif 157.5 <= angle < 202.5:
                            self.touch_keys.add('a')
                            self.touch_active['move'] = 'a'
                        elif 202.5 <= angle < 247.5:
                            self.touch_keys.add('a')
                            self.touch_keys.add('w')
                            self.touch_active['move'] = 'aw'
                        elif 247.5 <= angle < 292.5:
                            self.touch_keys.add('w')
                            self.touch_active['move'] = 'w'
                        elif 292.5 <= angle < 337.5:
                            self.touch_keys.add('w')
                            self.touch_keys.add('d')
                            self.touch_active['move'] = 'wd'
                elif not pressed:
                    self.touch_active.pop('move', None)
                    self.touch_keys.clear()
                return
            
            # Handle action buttons
            if pressed:
                for control, item_id in self.touch_controls.items():
                    if control in ['attack', 'block', 'fly_up', 'fly_down']:
                        bbox = self.canvas.bbox(item_id)
                        if bbox and bbox[0] <= x <= bbox[2] and bbox[1] <= y <= bbox[3]:
                            if control == 'attack':
                                self.touch_keys.add('space')
                                self.touch_active['attack'] = True
                            elif control == 'block':
                                self.touch_keys.add('g')
                                self.touch_active['block'] = True
                            elif control == 'fly_up':
                                self.touch_keys.add('q')
                                self.touch_active['fly_up'] = True
                            elif control == 'fly_down':
                                self.touch_keys.add('e')
                                self.touch_active['fly_down'] = True
                            return

    def cycle_difficulty(self):
        """Cycle through difficulty levels"""
        current_index = self.difficulty_keys.index(self.difficulty)
        next_index = (current_index + 1) % len(self.difficulty_keys)
        self.difficulty = self.difficulty_keys[next_index]
        print(f"Difficulty changed to: {self.difficulty_names[next_index]}")

    def get_difficulty_display(self):
        """Get current difficulty for display"""
        index = self.difficulty_keys.index(self.difficulty)
        return self.difficulty_names[index]

    def handle_popup_action(self, action):
        """Handle popup menu actions"""
        if action == "pause_resume":
            self.game_paused = not self.game_paused
            self.show_popup = False
        elif action == "difficulty":
            self.cycle_difficulty()
        elif action == "main_menu":
            self.game_state = "main_menu"
            self.selected_button = 0
            self.show_popup = False
            self.game_paused = False
        elif action == "quit":
            self.on_close()

    def update_popup_highlights(self):
        """Update popup button highlights"""
        for idx, (button_name, button_id) in enumerate(self.popup_buttons.items()):
            if idx == self.popup_selected:
                self.canvas.itemconfig(button_id, fill="darkgreen", outline="yellow", width=4)
            else:
                self.canvas.itemconfig(button_id, fill="darkblue", outline="white", width=2)

    def key_press(self, event):
        key = event.keysym.lower()
        self.keyboard_keys.add(key)
        
        # F1 for controller debug
        if key == 'f1' and CONTROLLER_AVAILABLE:
            self.controller_debug = not self.controller_debug
            print(f"Controller debug: {'ON' if self.controller_debug else 'OFF'}")
            return
        
        # M key for pause - only trigger on key press, not hold
        if self.game_state == "playing" and key == 'm' and 'm' not in self.prev_menu_keys:
            self.toggle_pause_menu()
            return

    def key_release(self, event):
        self.keyboard_keys.discard(event.keysym.lower())

    def handle_button_press(self, button_name):
        if button_name == "game1":
            self.start_game("ground", False)
        elif button_name == "game2":
            self.start_game("flying", False)
        elif button_name == "game3":
            self.start_game("ground", True)
        elif button_name == "game4":
            self.start_game("flying", True)
        elif button_name == "restart":
            self.start_game(self.game_mode, self.multiplayer)
        elif button_name == "main_menu":
            self.game_state = "main_menu"
            self.selected_button = 0

    def update_button_highlights(self):
        # Add safety check to prevent errors when menu_buttons is empty
        if len(self.menu_buttons) == 0:
            return
            
        for idx, (button_name, button_id) in enumerate(self.menu_buttons.items()):
            if idx == self.selected_button:
                self.canvas.itemconfig(button_id, fill="darkgreen", outline="yellow", width=4)
            else:
                self.canvas.itemconfig(button_id, fill="darkblue", outline="white", width=2)

    def on_close(self):
        self.running = False
        self.root.destroy()

    def start_game(self, mode, multiplayer=False):
        self.game_state = "playing"
        self.game_mode = mode
        self.multiplayer = multiplayer
        self.game_paused = False
        self.show_popup = False
        flying_enabled = (mode == "flying")
        
        # Characters start on ground with appropriate spacing for much tighter arena
        player_y = -3
        enemy_y = -3
            
        self.player = Character(Vector3(-5, player_y, 0), "#FF0000", True, flying_enabled, self.difficulty, 1)
        
        if multiplayer:
            self.enemy = Character(Vector3(5, enemy_y, 0), "#0000FF", True, flying_enabled, self.difficulty, 2)
        else:
            self.enemy = Character(Vector3(5, enemy_y, 0), "#0000FF", False, flying_enabled, self.difficulty, 2)
        
        self.player.facing = Vector3(1, 0, 0)
        self.enemy.facing = Vector3(-1, 0, 0)

    def update(self, dt):
        if CONTROLLER_AVAILABLE:
            self.read_controller_input()
        self.merge_input_sources()
        self.handle_menu_navigation()
            
        if self.game_state != "playing" or self.game_paused:
            return

        if self.multiplayer:
            player1_input = self.get_player_input(1)
            player2_input = self.get_player_input(2)
            self.player.update(dt, self.enemy, player1_input, self.audio_manager, self.game_mode)
            self.enemy.update(dt, self.player, player2_input, self.audio_manager, self.game_mode)
        else:
            self.player.update(dt, self.enemy, self.keys_pressed, self.audio_manager, self.game_mode)
            self.enemy.update(dt, self.player, None, self.audio_manager, self.game_mode)

        # Check win conditions
        if self.player.health <= 0:
            self.losses += 1
            self.game_state = "game_over"
            self.game_paused = False
            self.audio_manager.play_sound('player_defeat')
        elif self.enemy.health <= 0:
            self.wins += 1
            self.game_state = "game_over"
            self.game_paused = False
            self.audio_manager.play_sound('player_victory')

    def project_3d(self, point):
        """Better 3D projection with wider FOV"""
        cam_x = point.x - self.camera_pos.x
        cam_y = point.y - self.camera_pos.y
        cam_z = point.z - self.camera_pos.z

        cos_a = math.cos(self.camera_angle)
        sin_a = math.sin(self.camera_angle)

        new_x = cam_x * cos_a - cam_z * sin_a
        new_z = cam_x * sin_a + cam_z * cos_a

        if new_z <= 0.1:
            return None

        # Use responsive projection
        fov_scale = self.camera_fov * self.ui_scale
        screen_x = (new_x / new_z) * fov_scale + self.canvas_width // 2
        screen_y = (-cam_y / new_z) * fov_scale + self.canvas_height // 2

        return (int(screen_x), int(screen_y))

    def draw_character(self, char):
        """Draw character with all parts"""
        color = char.get_display_color()
        parts = []

        # Body
        parts.append((char.pos.z, lambda: self.draw_box(char.pos, 1.5, 2, 0.8, color)))

        # Neck
        neck_height = 1.2 if not char.is_player else 1.0
        parts.append((char.pos.z, lambda: self.draw_box(char.pos + Vector3(0, 1.5, 0), 1.0, neck_height, 1.0, color)))

        # Head
        head_y_offset = 2.7 if not char.is_player else 2.5
        head_size = 1.3 if not char.is_player else 1.0
        parts.append((char.pos.z, lambda: self.draw_box(char.pos + Vector3(0, head_y_offset, 0), head_size, head_size, head_size, color)))

        # Arms
        left_shoulder = char.pos + Vector3(-0.9, 1.0, 0)
        parts.append((left_shoulder.z, lambda: self.draw_box(left_shoulder, 0.6, 1.4, 0.6, color)))
        
        left_elbow = left_shoulder + Vector3(0, -0.7, 0)
        arm_facing = char.locked_facing if char.locked_facing else char.facing
        if abs(arm_facing.x) > abs(arm_facing.z):
            forearm_offset = Vector3(arm_facing.x * 0.6, 0, 0)
            forearm_dims = (1.2, 0.5, 0.5)
        else:
            forearm_offset = Vector3(0, 0, arm_facing.z * 0.6)
            forearm_dims = (0.5, 0.5, 1.2)
        
        forearm_pos = left_elbow + forearm_offset
        parts.append((forearm_pos.z, lambda: self.draw_box(forearm_pos, *forearm_dims, color)))

        right_shoulder = char.pos + Vector3(0.9, 1.0, 0)
        parts.append((right_shoulder.z, lambda: self.draw_box(right_shoulder, 0.6, 1.4, 0.6, color)))
        
        right_elbow = right_shoulder + Vector3(0, -0.7, 0)
        right_forearm_pos = right_elbow + forearm_offset
        parts.append((right_forearm_pos.z, lambda: self.draw_box(right_forearm_pos, *forearm_dims, color)))

        # Legs
        left_leg_pos = char.pos + Vector3(-0.4, -2, 0)
        right_leg_pos = char.pos + Vector3(0.4, -2, 0)
        parts.append((left_leg_pos.z, lambda: self.draw_box(left_leg_pos, 0.7, 2, 0.7, color)))
        parts.append((right_leg_pos.z, lambda: self.draw_box(right_leg_pos, 0.7, 2, 0.7, color)))

        # Weapon positioning with animations and proper blocking
        weapon_facing = char.locked_facing if char.locked_facing else char.facing
        sword_base = char.pos
        
        # Simple sword animation - blocky up/down movement every 0.5 seconds
        animation_time = time.time() % 1.0  # 1 second cycle
        if animation_time < 0.5:
            sword_bob = 0.1  # Up position
        else:
            sword_bob = -0.1  # Down position
        
        if char.state == "attacking":
            # Flash sword color when blocked
            if char.sword_flash_timer > 0 and int(char.sword_flash_timer * 10) % 2:
                sword_color = "#FFFFFF"  # Flash white
            else:
                sword_color = "#FFD700" if char.is_player else "#FF6347"
            sword_multiplier = 1.1 if not char.is_player else 1.0
            
            # Sword positioned in front when attacking (with animation)
            sword_pos = sword_base + weapon_facing * 2.5 + Vector3(0, 1.0 + sword_bob, 0)
            
            if abs(weapon_facing.x) > abs(weapon_facing.z):
                width = 5.0 * sword_multiplier
                height = 0.3 * sword_multiplier
                depth = 0.3 * sword_multiplier
            else:
                width = 0.3 * sword_multiplier
                height = 0.3 * sword_multiplier
                depth = 5.0 * sword_multiplier
            
            parts.append((sword_pos.z, lambda w=width, h=height, d=depth, c=sword_color, pos=sword_pos: self.draw_box(pos, w, h, d, c)))
                
        elif char.state == "blocking":
            # Shield
            base_shield_color = "#4169E1" if char.is_player else "#DC143C"
            shield_color = "#9370DB" if char.block_flash_timer > 0 else base_shield_color
            
            shield_pos = char.pos + weapon_facing * 1.8 + Vector3(0, 0.5, 0)
            shield_multiplier = 1.1 if not char.is_player else 1.0
            
            if abs(weapon_facing.x) > abs(weapon_facing.z):
                width = 0.4 * shield_multiplier
                height = 3.0 * shield_multiplier
                depth = 2.5 * shield_multiplier
                parts.append((shield_pos.z, lambda w=width, h=height, d=depth, c=shield_color, pos=shield_pos: self.draw_box(pos, w, h, d, c)))
            else:
                width = 2.5 * shield_multiplier
                height = 3.0 * shield_multiplier
                depth = 0.4 * shield_multiplier
                parts.append((shield_pos.z, lambda w=width, h=height, d=depth, c=shield_color, pos=shield_pos: self.draw_box(pos, w, h, d, c)))

            # Sword positioned near shield, not through player
            sword_color = "#FFD700" if char.is_player else "#FF6347"
            sword_multiplier = 1.1 if not char.is_player else 1.0
            
            if abs(weapon_facing.x) > abs(weapon_facing.z):
                # Shield facing left/right, sword positioned near shield edge
                shield_side_offset = Vector3(0, 0, 1.2) if weapon_facing.x > 0 else Vector3(0, 0, -1.2)
                sword_pos = shield_pos + shield_side_offset + Vector3(0, 0.5 + sword_bob, 0)
                width = 0.3 * sword_multiplier
                height = 0.3 * sword_multiplier
                depth = 3.0 * sword_multiplier  # Sword along Z axis
                parts.append((sword_pos.z, lambda w=width, h=height, d=depth, c=sword_color, pos=sword_pos: self.draw_box(pos, w, h, d, c)))
            else:
                # Shield facing forward/back, sword positioned near shield edge
                shield_side_offset = Vector3(1.2, 0, 0) if weapon_facing.z > 0 else Vector3(-1.2, 0, 0)
                sword_pos = shield_pos + shield_side_offset + Vector3(0, 0.5 + sword_bob, 0)
                width = 3.0 * sword_multiplier  # Sword along X axis
                height = 0.3 * sword_multiplier
                depth = 0.3 * sword_multiplier
                parts.append((sword_pos.z, lambda w=width, h=height, d=depth, c=sword_color, pos=sword_pos: self.draw_box(pos, w, h, d, c)))
        else:
            # Sword held upright (idle state) with animation
            sword_color = "#FFD700" if char.is_player else "#FF6347"
            sword_multiplier = 1.1 if not char.is_player else 1.0
            
            sword_pos = char.pos + char.facing * 1.2 + Vector3(0, 2.0 + sword_bob, 0)
            width = 0.3 * sword_multiplier
            height = 4.0 * sword_multiplier
            depth = 0.3 * sword_multiplier
            parts.append((sword_pos.z, lambda w=width, h=height, d=depth, c=sword_color, pos=sword_pos: self.draw_box(pos, w, h, d, c)))

        return sorted(parts, key=lambda x: x[0], reverse=True)

    def draw_box(self, center, width, height, depth, color):
        """Draw a 3D box"""
        hw, hh, hd = width/2, height/2, depth/2
        verts = [
            Vector3(center.x - hw, center.y - hh, center.z - hd),
            Vector3(center.x + hw, center.y - hh, center.z - hd),
            Vector3(center.x + hw, center.y + hh, center.z - hd),
            Vector3(center.x - hw, center.y + hh, center.z - hd),
            Vector3(center.x - hw, center.y - hh, center.z + hd),
            Vector3(center.x + hw, center.y - hh, center.z + hd),
            Vector3(center.x + hw, center.y + hh, center.z + hd),
            Vector3(center.x - hw, center.y + hh, center.z + hd),
        ]
        projected = []
        for v in verts:
            p = self.project_3d(v)
            if p is None:
                return
            projected.append(p)

        faces = [
            [0, 1, 2, 3],
            [4, 5, 6, 7],
            [0, 1, 5, 4],
            [2, 3, 7, 6],
            [0, 3, 7, 4],
            [1, 2, 6, 5],
        ]
        face_depths = []
        for face in faces:
            avg_z = sum(verts[i].z for i in face) / 4
            face_depths.append((avg_z, face))
        face_depths.sort(key=lambda x: x[0], reverse=True)

        for _, face in face_depths:
            pts = []
            for i in face:
                pts.extend(projected[i])
            self.canvas.create_polygon(pts, fill=color, outline="white", width=1)

    def draw_boundaries(self):
        """Draw much tighter arena boundaries to prevent bottom screen movement"""
        bc = "#666666"
        
        # Much tighter grid - especially Z axis to prevent moving toward camera
        grid_x = 14  # X boundaries
        grid_z = 10  # Z boundaries (much tighter toward camera)
        step = 2
        
        # Draw grid lines
        for i in range(-grid_x, grid_x+1, step):
            p1 = self.project_3d(Vector3(i, -3, -grid_z))
            p2 = self.project_3d(Vector3(i, -3, grid_z))
            if p1 and p2:
                self.canvas.create_line(p1, p2, fill="#333333")
                
        for i in range(-grid_z, grid_z+1, step):
            p3 = self.project_3d(Vector3(-grid_x, -3, i))
            p4 = self.project_3d(Vector3(grid_x, -3, i))
            if p3 and p4:
                self.canvas.create_line(p3, p4, fill="#333333")

        # Floor boundaries
        for z in (-grid_z, grid_z):
            p1 = self.project_3d(Vector3(-grid_x, -3, z))
            p2 = self.project_3d(Vector3(grid_x, -3, z))
            if p1 and p2:
                self.canvas.create_line(p1, p2, fill=bc, width=3)
        for x in (-grid_x, grid_x):
            p1 = self.project_3d(Vector3(x, -3, -grid_z))
            p2 = self.project_3d(Vector3(x, -3, grid_z))
            if p1 and p2:
                self.canvas.create_line(p1, p2, fill=bc, width=3)

        # Ceiling boundaries (only in flying mode)
        if self.game_mode == "flying":
            ceiling_height = 12
            for z in (-grid_z, grid_z):
                p1 = self.project_3d(Vector3(-grid_x, ceiling_height, z))
                p2 = self.project_3d(Vector3(grid_x, ceiling_height, z))
                if p1 and p2:
                    self.canvas.create_line(p1, p2, fill=bc, width=2)
            for x in (-grid_x, grid_x):
                p1 = self.project_3d(Vector3(x, ceiling_height, -grid_z))
                p2 = self.project_3d(Vector3(x, ceiling_height, grid_z))
                if p1 and p2:
                    self.canvas.create_line(p1, p2, fill=bc, width=2)

            # Vertical edges
            corners = [
                Vector3(-grid_x, -3, -grid_z), Vector3(grid_x, -3, -grid_z),
                Vector3(grid_x, -3, grid_z), Vector3(-grid_x, -3, grid_z)
            ]
            for corner in corners:
                p1 = self.project_3d(corner)
                p2 = self.project_3d(corner + Vector3(0, ceiling_height + 3, 0))
                if p1 and p2:
                    self.canvas.create_line(p1, p2, fill=bc, width=2)

    def render_popup_menu(self):
        """Render the popup menu overlay with scaling"""
        if not self.show_popup:
            return
        
        # Semi-transparent overlay
        self.canvas.create_rectangle(0, 0, self.canvas_width, self.canvas_height, 
                                   fill="black", stipple="gray25", tags="popup")
        
        # Scaled popup
        scale = self.ui_scale
        popup_x, popup_y = self.canvas_width // 2, self.canvas_height // 2
        popup_w, popup_h = int(300 * scale), int(320 * scale)
        
        self.canvas.create_rectangle(popup_x - popup_w//2, popup_y - popup_h//2,
                                   popup_x + popup_w//2, popup_y + popup_h//2,
                                   fill="darkgray", outline="white", width=3, tags="popup")
        
        self.popup_buttons.clear()
        
        # Title
        menu_title = "PAUSED" if self.game_paused else "MENU"
        self.canvas.create_text(popup_x, popup_y - int(120 * scale), text=menu_title, 
                               fill="yellow", font=("Arial", int(20 * scale), "bold"), tags="popup")
        
        # Buttons with scaling
        button_height = int(40 * scale)
        button_width = int(240 * scale)
        
        # Pause/Resume button
        pause_text = "▶️ Resume Game" if self.game_paused else "⏸️ Pause Game"
        pause_btn = self.canvas.create_rectangle(popup_x - button_width//2, popup_y - int(80 * scale),
                                               popup_x + button_width//2, popup_y - int(80 * scale) + button_height,
                                               fill="darkblue", outline="white", width=2, tags="popup")
        self.popup_buttons["pause_resume"] = pause_btn
        self.canvas.create_text(popup_x, popup_y - int(60 * scale), text=pause_text,
                               fill="white", font=("Arial", int(14 * scale), "bold"), tags="popup")
        
        # Difficulty button
        difficulty_btn = self.canvas.create_rectangle(popup_x - button_width//2, popup_y - int(35 * scale),
                                                    popup_x + button_width//2, popup_y - int(35 * scale) + button_height,
                                                    fill="darkblue", outline="white", width=2, tags="popup")
        self.popup_buttons["difficulty"] = difficulty_btn
        self.canvas.create_text(popup_x, popup_y - int(15 * scale), text=f"Difficulty: {self.get_difficulty_display()}",
                               fill="white", font=("Arial", int(14 * scale), "bold"), tags="popup")
        
        # Main Menu button
        main_menu_btn = self.canvas.create_rectangle(popup_x - button_width//2, popup_y + int(10 * scale),
                                                   popup_x + button_width//2, popup_y + int(10 * scale) + button_height,
                                                   fill="darkblue", outline="white", width=2, tags="popup")
        self.popup_buttons["main_menu"] = main_menu_btn
        self.canvas.create_text(popup_x, popup_y + int(30 * scale), text="Main Menu",
                               fill="white", font=("Arial", int(14 * scale), "bold"), tags="popup")
        
        # Quit button
        quit_btn = self.canvas.create_rectangle(popup_x - button_width//2, popup_y + int(55 * scale),
                                              popup_x + button_width//2, popup_y + int(55 * scale) + button_height,
                                              fill="darkblue", outline="white", width=2, tags="popup")
        self.popup_buttons["quit"] = quit_btn
        self.canvas.create_text(popup_x, popup_y + int(75 * scale), text="Quit Game",
                               fill="white", font=("Arial", int(14 * scale), "bold"), tags="popup")
        
        # Instructions
        controller_text = "Use D-pad + A to navigate" if CONTROLLER_AVAILABLE and self.controllers else "Use Up/Down/WASD to navigate"
        self.canvas.create_text(popup_x, popup_y + int(120 * scale), text=controller_text,
                               fill="lightgray", font=("Arial", int(10 * scale)), tags="popup")
        self.canvas.create_text(popup_x, popup_y + int(135 * scale), text="Press Enter/A to select, Escape/B to close",
                               fill="lightgray", font=("Arial", int(10 * scale)), tags="popup")
        
        self.update_popup_highlights()

    def render(self):
        self.canvas.delete("all")

        if self.game_state == "main_menu":
            self.render_main_menu()
        elif self.game_state == "playing":
            self.render_game()
        elif self.game_state == "game_over":
            self.render_game_over()

        self.render_sound_button()
        self.render_menu_button()
        
        if self.show_popup:
            self.render_popup_menu()

    def render_main_menu(self):
        """Scaled main menu"""
        self.menu_buttons.clear()
        scale = self.ui_scale
        
        center_x = self.canvas_width // 2
        
        # Title
        self.canvas.create_text(center_x, int(80 * scale), text="3D KNIGHT COMBAT", 
                                fill="white", font=("Arial", int(28 * scale), "bold"))
        self.canvas.create_text(center_x, int(105 * scale), text="TOUCH + CONTROLLER SUPPORT", 
                                fill="lime", font=("Arial", int(14 * scale), "bold"))
        
        # Controller status
        if CONTROLLER_AVAILABLE and self.controllers:
            controller_text = f"🎮 {len(self.controllers)} controller(s) detected"
            if len(self.controllers) >= 2:
                controller_text += " - MULTIPLAYER READY!"
            self.canvas.create_text(center_x, int(125 * scale), text=controller_text, 
                                    fill="lightgreen", font=("Arial", int(11 * scale)))
        else:
            if CONTROLLER_AVAILABLE:
                controller_text = "🎮 No controllers detected"
            else:
                controller_text = "⚠️ pygame not found - install for controller support"
            self.canvas.create_text(center_x, int(125 * scale), text=controller_text, 
                                    fill="orange", font=("Arial", int(11 * scale)))
        
        # Audio status
        audio_status = f"🔊 Audio: {AUDIO_SYSTEM if AUDIO_AVAILABLE else 'None'}"
        self.canvas.create_text(center_x, int(145 * scale), text=audio_status, 
                                fill="lightgreen" if AUDIO_AVAILABLE else "orange", font=("Arial", int(10 * scale)))
        
        # Mode descriptions
        self.canvas.create_text(center_x, int(170 * scale), text="Choose Your Battle Mode:",
                                fill="gray", font=("Arial", int(16 * scale)))
        
        # Difficulty display
        self.canvas.create_text(center_x, int(190 * scale), text=f"Current Difficulty: {self.get_difficulty_display()}",
                                fill="yellow", font=("Arial", int(14 * scale), "bold"))
        self.canvas.create_text(center_x, int(205 * scale), text="(Press M or Menu button to change)",
                                fill="gray", font=("Arial", int(10 * scale)))
        
        # Game buttons with scaling
        button_width = int(300 * scale)
        button_height = int(50 * scale)
        
        # Game 1 button
        y1 = int(230 * scale)
        game1_button = self.canvas.create_rectangle(int(50 * scale), y1, 
                                                   int(50 * scale) + button_width, y1 + button_height, 
                                                   fill="darkblue", outline="white", width=2)
        self.menu_buttons["game1"] = game1_button
        self.canvas.create_text(int(200 * scale), y1 + int(15 * scale), text="GAME 1: GROUND COMBAT",
                                fill="white", font=("Arial", int(14 * scale), "bold"))
        self.canvas.create_text(int(200 * scale), y1 + int(35 * scale), text="Single Player vs AI",
                                fill="orange", font=("Arial", int(11 * scale)))
        
        # Game 2 button
        game2_button = self.canvas.create_rectangle(self.canvas_width - int(350 * scale), y1, 
                                                   self.canvas_width - int(50 * scale), y1 + button_height, 
                                                   fill="darkblue", outline="white", width=2)
        self.menu_buttons["game2"] = game2_button
        self.canvas.create_text(self.canvas_width - int(200 * scale), y1 + int(15 * scale), text="GAME 2: AERIAL COMBAT",
                                fill="white", font=("Arial", int(14 * scale), "bold"))
        self.canvas.create_text(self.canvas_width - int(200 * scale), y1 + int(35 * scale), text="Single Player vs AI",
                                fill="lightgreen", font=("Arial", int(11 * scale)))
        
        # Game 3 button
        y2 = int(295 * scale)
        game3_button = self.canvas.create_rectangle(int(50 * scale), y2, 
                                                   int(50 * scale) + button_width, y2 + button_height, 
                                                   fill="darkred", outline="white", width=2)
        self.menu_buttons["game3"] = game3_button
        self.canvas.create_text(int(200 * scale), y2 + int(15 * scale), text="GAME 3: GROUND COMBAT",
                                fill="white", font=("Arial", int(14 * scale), "bold"))
        self.canvas.create_text(int(200 * scale), y2 + int(35 * scale), text="MULTIPLAYER 2P",
                                fill="yellow", font=("Arial", int(11 * scale), "bold"))
        
        # Game 4 button
        game4_button = self.canvas.create_rectangle(self.canvas_width - int(350 * scale), y2, 
                                                   self.canvas_width - int(50 * scale), y2 + button_height, 
                                                   fill="darkred", outline="white", width=2)
        self.menu_buttons["game4"] = game4_button
        self.canvas.create_text(self.canvas_width - int(200 * scale), y2 + int(15 * scale), text="GAME 4: AERIAL COMBAT",
                                fill="white", font=("Arial", int(14 * scale), "bold"))
        self.canvas.create_text(self.canvas_width - int(200 * scale), y2 + int(35 * scale), text="MULTIPLAYER 2P",
                                fill="yellow", font=("Arial", int(11 * scale), "bold"))
        
        # Controls explanation
        self.canvas.create_text(center_x, int(370 * scale), text="MULTIPLAYER CONTROLS:",
                                fill="lime", font=("Arial", int(14 * scale), "bold"))
        self.canvas.create_text(center_x, int(390 * scale), text="Player 1 (Red): WASD + Space + G  |  Player 2 (Blue): Arrow Keys + K + L",
                                fill="white", font=("Arial", int(12 * scale)))
        self.canvas.create_text(center_x, int(410 * scale), text="Flying: Player 1 QE  |  Player 2 IO  |  Controllers auto-map to players",
                                fill="cyan", font=("Arial", int(11 * scale)))
        
        # Game mode differences
        self.canvas.create_text(center_x, int(440 * scale), text="Ground: 4-Dir movement, strict blocking  |  Aerial: Full 3D, lenient blocking",
                                fill="gray", font=("Arial", int(11 * scale)))
        self.canvas.create_text(center_x, int(460 * scale), text="✅ TOUCH CONTROLS + CONTROLLER SUPPORT + Responsive UI",
                                fill="lime", font=("Arial", int(11 * scale), "bold"))
        
        # Instructions
        if CONTROLLER_AVAILABLE and self.controllers:
            instruction_text = "✅ D-pad + A button work in all menus | Start = Pause/Unpause"
        else:
            instruction_text = "Use WASD/Arrow keys for menu navigation | Enter to select"
        self.canvas.create_text(center_x, self.canvas_height - int(80 * scale), text=instruction_text,
                                fill="lightgray", font=("Arial", int(10 * scale)))
        self.canvas.create_text(center_x, self.canvas_height - int(60 * scale), text="Left Click/Touch = Attack | Right Click = Block | Press F1 for controller debug",
                                fill="lightgray", font=("Arial", int(10 * scale)))
        
        # Update button highlights
        self.update_button_highlights()

    def render_game(self):
        """Scaled game rendering"""
        self.draw_boundaries()

        player_parts = self.draw_character(self.player)
        enemy_parts = self.draw_character(self.enemy)
        
        all_parts = player_parts + enemy_parts
        all_parts.sort(key=lambda x: x[0], reverse=True)
        
        for z_depth, draw_func in all_parts:
            draw_func()

        scale = self.ui_scale
        center_x = self.canvas_width // 2

        # Score
        self.canvas.create_text(center_x, int(30 * scale),
                                text=f"Wins: {self.wins}  Losses: {self.losses}",
                                fill="white", font=("Arial", int(16 * scale), "bold"))
        
        # Game mode and difficulty indicator
        if self.multiplayer:
            if self.game_mode == "ground":
                mode_text = "MULTIPLAYER GROUND MODE (4-DIR, SLOW MOVE WHILE FIGHTING)"
                mode_color = "#FF8800"
                block_text = "Blocking: Must face attacker"
            else:
                mode_text = "MULTIPLAYER FLYING MODE (FULL 3D, SLOW MOVE WHILE FIGHTING)"
                mode_color = "#00FF88" 
                block_text = "Blocking: 180° defense"
        else:
            if self.game_mode == "ground":
                mode_text = "GROUND MODE (4-DIR, SLOW MOVE WHILE FIGHTING)"
                mode_color = "#FF8800"
                block_text = "Blocking: Must face attacker"
            else:
                mode_text = "FLYING MODE (FULL 3D, SLOW MOVE WHILE FIGHTING)"
                mode_color = "#00FF88" 
                block_text = "Blocking: 180° defense"
        
        pause_text = " - PAUSED" if self.game_paused else ""
        self.canvas.create_text(center_x, int(50 * scale),
                                text=f"{mode_text} - {self.get_difficulty_display()}{pause_text}",
                                fill=mode_color, font=("Arial", int(14 * scale), "bold"))
        
        self.canvas.create_text(center_x, int(70 * scale), text=block_text,
                                fill="cyan", font=("Arial", int(11 * scale)))

        # Health bars & states
        if self.multiplayer:
            labels = [
                ("Player 1", self.player, int(100 * scale), "#FF6666"),
                ("Player 2", self.enemy, self.canvas_width - int(100 * scale), "#6666FF")
            ]
        else:
            labels = [
                ("Player", self.player, int(100 * scale), "#FF6666"),
                ("Enemy", self.enemy, self.canvas_width - int(100 * scale), "#6666FF")
            ]
        
        for idx, (label, char, x, col) in enumerate(labels):
            self.canvas.create_text(x, int(80 * scale), text=label, fill=col, font=("Arial", int(12 * scale), "bold"))
            bw, bh = int(150 * scale), int(20 * scale)
            pct = char.health / char.max_health
            self.canvas.create_rectangle(x-bw//2, int(90 * scale), x+bw//2, int(90 * scale)+bh, fill="#333333", outline="white")
            self.canvas.create_rectangle(x-bw//2, int(90 * scale), x-bw//2 + int(bw*pct), int(90 * scale)+bh, fill=col)
            
            # Show state
            state_display = ""
            if char.state == "falling":
                state_display = "⬇️ FALLING!"
            else:
                state_display = char.state.upper()
            
            self.canvas.create_text(x, int(120 * scale), text=f"State: {state_display}", fill=col, font=("Arial", int(10 * scale)))
            self.canvas.create_text(x, int(140 * scale), text=f"Facing: {char.get_facing_direction()}", fill=col, font=("Arial", int(10 * scale)))
            
            # Show Y position only in flying mode
            if self.game_mode == "flying":
                self.canvas.create_text(x, int(160 * scale), text=f"Y: {char.pos.y:.1f}", fill=col, font=("Arial", int(10 * scale)))

        # Controls text
        if self.multiplayer:
            if self.game_mode == "ground":
                controls_text = "P1: WASD/Space/G | P2: Arrows/K/L | Controllers auto-map | Start/M: Pause | 25% speed while fighting"
            else:
                controls_text = "P1: WASD/QE/Space/G | P2: Arrows/IO/K/L | Controllers auto-map | Start/M: Pause | 25% speed while fighting"
        else:
            if self.game_mode == "ground":
                controls_text = "4-DIR: WASD/Left-Stick | A/Space: Attack | B/G: Block | Start/M: Pause | 25% speed while fighting"
            else:
                controls_text = "Move: WASD/Left-Stick | Fly: QE/Right-Stick-Y/L1-R1 | A/Space: Attack | B/G: Block | Start/M: Pause | 25% speed while fighting"
        
        self.canvas.create_text(center_x, self.canvas_height - int(20 * scale), text=controls_text, 
                               fill="gray", font=("Arial", int(8 * scale)))

        # Touch controls
        self.create_touch_controls()

    def render_game_over(self):
        """Scaled game over screen"""
        self.draw_boundaries()

        # Draw characters one final time
        if self.player and self.enemy:
            player_parts = self.draw_character(self.player)
            enemy_parts = self.draw_character(self.enemy)
            all_parts = player_parts + enemy_parts
            all_parts.sort(key=lambda x: x[0], reverse=True)
            for z_depth, draw_func in all_parts:
                draw_func()

        scale = self.ui_scale
        center_x = self.canvas_width // 2
        center_y = self.canvas_height // 2

        # Game over overlay
        overlay_width = int(500 * scale)
        overlay_height = int(300 * scale)
        self.canvas.create_rectangle(center_x - overlay_width//2, center_y - overlay_height//2, 
                                   center_x + overlay_width//2, center_y + overlay_height//2, 
                                   fill="black", stipple="gray50", outline="white", width=2)
        
        self.menu_buttons.clear()
        
        # Result message
        if self.multiplayer:
            if self.enemy.health <= 0:
                msg = "PLAYER 1 WINS!"
                color = "gold"
            else:
                msg = "PLAYER 2 WINS!"
                color = "gold"
        else:
            msg = "VICTORY!" if self.enemy.health <= 0 else "DEFEAT!"
            color = "gold" if msg == "VICTORY!" else "red"
        
        self.canvas.create_text(center_x, center_y - int(100 * scale), text=msg, 
                               fill=color, font=("Arial", int(36 * scale), "bold"))
        self.canvas.create_text(center_x, center_y - int(50 * scale), text=f"Final Score: {self.wins} - {self.losses}", 
                                fill="white", font=("Arial", int(18 * scale)))
        
        # Buttons
        button_width = int(200 * scale)
        button_height = int(50 * scale)
        
        # Restart button
        restart_button = self.canvas.create_rectangle(center_x - button_width - int(10 * scale), center_y, 
                                                     center_x - int(10 * scale), center_y + button_height, 
                                                     fill="darkblue", outline="white", width=2)
        self.menu_buttons["restart"] = restart_button
        self.canvas.create_text(center_x - button_width//2 - int(10 * scale), center_y + button_height//2, text="RESTART", 
                                fill="white", font=("Arial", int(16 * scale), "bold"))
        
        # Main Menu button
        menu_button = self.canvas.create_rectangle(center_x + int(10 * scale), center_y, 
                                                  center_x + button_width + int(10 * scale), center_y + button_height, 
                                                  fill="darkblue", outline="white", width=2)
        self.menu_buttons["main_menu"] = menu_button
        self.canvas.create_text(center_x + button_width//2 + int(10 * scale), center_y + button_height//2, text="MAIN MENU", 
                                fill="white", font=("Arial", int(16 * scale), "bold"))
        
        # Instructions
        self.canvas.create_text(center_x, center_y + int(90 * scale), text="Use Arrow Keys/WASD/D-pad to navigate, Enter/A to select",
                                fill="lightgray", font=("Arial", int(12 * scale)))
        self.canvas.create_text(center_x, center_y + int(110 * scale), text="Or click/touch the buttons",
                                fill="lightgray", font=("Arial", int(12 * scale)))
        
        self.update_button_highlights()

    def render_sound_button(self):
        """Scaled sound button"""
        scale = self.ui_scale
        button_size = int(40 * scale)
        margin = int(10 * scale)
        
        # Sound toggle button in top right
        button_text = "🔇" if self.audio_manager.muted else "🔊"
        self.sound_button_id = self.canvas.create_rectangle(
            self.canvas_width - margin - button_size*2 - margin, margin, 
            self.canvas_width - margin - button_size - margin, margin + button_size, 
            fill="gray", outline="white", width=1)
        self.canvas.create_text(self.canvas_width - margin - button_size*1.5 - margin, 
                               margin + button_size//2, text=button_text, 
                               fill="white", font=("Arial", int(16 * scale)))

    def render_menu_button(self):
        """Scaled menu button"""
        scale = self.ui_scale
        button_size = int(40 * scale)
        margin = int(10 * scale)
        
        # Menu button next to sound button
        self.menu_button_id = self.canvas.create_rectangle(
            self.canvas_width - margin - button_size, margin, 
            self.canvas_width - margin, margin + button_size, 
            fill="gray", outline="white", width=1)
        self.canvas.create_text(self.canvas_width - margin - button_size//2, 
                               margin + button_size//2, text="☰", 
                               fill="white", font=("Arial", int(16 * scale)))

    def game_loop(self):
        if not self.running:
            return

        now = time.time()
        dt = now - self.last_time
        self.last_time = now
        dt = min(dt, 0.05)

        self.update(dt)
        self.render()
        self.root.after(16, self.game_loop)

    def run(self):
        self.root.mainloop()


if __name__ == "__main__":
    print("=" * 60)
    print("3D Knight Combat - TOUCH + CONTROLLER SUPPORT")
    print(f"Audio: {AUDIO_AVAILABLE} ({AUDIO_SYSTEM})")
    print(f"Controllers: {CONTROLLER_AVAILABLE}")
    print("=" * 60)
    print("✅ FEATURES:")
    print("   📱 FULL TOUCH CONTROLS - Virtual D-pad + action buttons")
    print("   🎮 CONTROLLER SUPPORT - Optional pygame (graceful fallback)")
    print("   🔊 AUDIO SUPPORT - Windows/Unix system sounds")
    print("   📐 RESPONSIVE UI - Scales with window size")
    print("   ⚔️ 4 GAME MODES - Ground/Aerial × Single/Multiplayer")
    print("   🤖 SMART AI - 5 difficulty levels")
    print("   🎯 3D COMBAT - Full physics and collision")
    print("   ✨ VISUAL EFFECTS - Sword animations, flashing, knockback")
    print("✅ LIBRARIES:")
    print("   📦 STANDARD: tkinter, math, time, random, subprocess, platform")
    if CONTROLLER_AVAILABLE:
        print("   🎮 OPTIONAL: pygame (for controller support)")
    else:
        print("   ⚠️ pygame not found - install with: pip install pygame")
    print("✅ TOUCH CONTROLS:")
    print("   📱 Virtual D-pad (8-directional in flying mode)")
    print("   🔴 Attack button (A)")
    print("   🔵 Block button (B)")
    print("   🟢 Fly Up/Down buttons (flying mode only)")
    print("   📐 Scales automatically with screen size")
    print("✅ CONTROLLER SUPPORT:")
    print("   🎮 Auto-detection and mapping")
    print("   🎯 Left stick: Movement")
    print("   🎯 Right stick: Flying (Y-axis)")
    print("   🎯 A button: Attack")
    print("   🎯 B button: Block")
    print("   🎯 Start button: Pause/Unpause")
    print("   🎯 D-pad: Menu navigation")
    print("   🎯 Triggers: Attack/Block (alternate)")
    print("   🎯 L1/R1: Fly Up/Down (alternate)")
    print("✅ MULTIPLAYER CONTROLS:")
    print("   Player 1 (Red): WASD + Space + G")
    print("   Player 2 (Blue): Arrow Keys + K + L")
    print("   Flying: P1=QE, P2=IO")
    print("   Controllers auto-map to players")
    print("✅ RUNS ON ANY PYTHON INSTALLATION!")
    print("   - No external libraries required for basic functionality")
    print("   - Optional pygame for enhanced controller support")
    print("   - Works on Windows, Mac, Linux")
    print("   - Works with Python 3.6+")
    print("   - Touch controls work on touchscreen devices")
    print("Press F1 for controller debug mode (if pygame available).")
    print("=" * 60)
    
    game = Game3D()
    game.run()
