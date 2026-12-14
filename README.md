# Asteroids

A Python implementation of the classic Asteroids arcade game using Pygame.

## Overview

Asteroids is a two-dimensional arcade game in which the player controls a spaceship, navigates a dynamically generated asteroid field and destroys asteroids using projectiles. Larger asteroids split into smaller, faster asteroids when destroyed, while a collision between the player and an asteroid ends the game.

The project explores object-oriented programming, real-time game loops, vector-based movement, collision detection and modular software architecture.

## Project Information

| Attribute | Details |
| --- | --- |
| Language | Python |
| Domain | Software Engineering / Game Development |
| Project type | Guided project |
| Learning resource | [Boot.dev](https://www.boot.dev) |
| Graphics library | Pygame 2.6.1 |
| Environment and package management | uv |
| Core implementation milestone | 14 December 2026 |
| Status | Foundational implementation complete |

## Development Methodology

Developed as part of the Boot.dev guided curriculum, with a focus on applying object-oriented programming concepts within a multi-module Python application through hands-on implementation, conceptual understanding and independent verification.

AI assistance was used for tutoring, progressive hints and code review. The implementation was developed manually, incorporating supporting code and scaffolding provided by Boot.dev. Game behaviour was tested interactively, with progressive verification through the Boot.dev CLI tests.

## Features

- Renders a two-dimensional game environment with a frame-rate limit of 60 FPS.
- Supports player rotation and forward and backward movement through keyboard input.
- Uses delta time for time-dependent movement and rotation.
- Generates asteroids of three sizes at random positions around the game boundary.
- Fires projectiles in the direction the player is facing.
- Limits projectile firing through a configurable 0.3-second cooldown.
- Detects collisions using circular hitboxes.
- Splits larger asteroids into two smaller, faster asteroids when struck.
- Removes the smallest asteroids and projectiles upon collision.
- Terminates the game when the player collides with an asteroid.
- Records game state and collision events in structured JSON Lines logs.

## Project Structure

```text
asteroids/
├── .gitignore
├── .python-version
├── README.md
├── asteroid.py
├── asteroidfield.py
├── circleshape.py
├── constants.py
├── logger.py
├── main.py
├── player.py
├── pyproject.toml
├── shot.py
└── uv.lock
```

### main.py

Responsible for application initialisation, sprite group management, the game loop, event processing, collision coordination, rendering and frame-rate management.

### circleshape.py

Provides a shared base class for circular game objects, including position, velocity, radius, sprite group registration and collision detection.

### player.py

Responsible for player-specific behaviour, spaceship rendering, keyboard input, movement, rotation, projectile creation and firing rate limiting.

### asteroid.py

Responsible for asteroid rendering, movement, destruction and splitting into smaller asteroids with diverging velocity vectors.

### asteroidfield.py

Responsible for timed asteroid generation, randomised spawn positions, sizes, directions and velocities.

### shot.py

Represents individual projectiles and manages their rendering and movement.

### constants.py

Centralises configuration values for the display, player, asteroids and projectile mechanics.

### logger.py

Records periodic game-state snapshots and gameplay events in JSON Lines format for debugging and curriculum verification.

### pyproject.toml, uv.lock and .python-version

Define project metadata, dependencies and the Python environment required to reproduce the project.

## Architecture

The application uses a group-based architecture in which the game loop coordinates objects through shared update and drawing interfaces. Individual classes retain responsibility for their own state and behaviour.

```mermaid
flowchart TD
    A[Application initialisation] --> B[Create sprite groups and game objects]
    B --> C[Game loop]
    C --> D[Log game state]
    D --> E[Process window events]
    E -->|Window closed| Z[Exit]
    E -->|Continue| F[Update sprite group]
    F --> G[Check player and asteroid collisions]
    G -->|Collision| H[Log player hit and end game]
    G -->|No collision| I[Clear screen]
    I --> J[Check projectile and asteroid collisions]
    J -->|Collision| K[Log hit, remove projectile and split asteroid]
    J -->|No collision| L[Draw active sprites]
    K --> L
    L --> M[Refresh display]
    M --> N[Limit frame rate and calculate delta time]
    N --> C

    classDef input fill:#b9cde2,stroke:#8299b1,color:#182b3d
    classDef process fill:#d9e4ef,stroke:#8299b1,color:#182b3d
    classDef error fill:#e4c9c9,stroke:#b58a8a,color:#422626
    classDef output fill:#c5ddd4,stroke:#82a99a,color:#183b30

    class A,B input
    class C,D,E,F,G,I,J,K,N process
    class H,Z error
    class L,M output
```

### Object-oriented architecture

`Player`, `Asteroid` and `Shot` inherit shared functionality from `CircleShape`, while implementing their own update and drawing behaviour. `AsteroidField` inherits directly from Pygame's sprite class and manages asteroid generation.

```mermaid
flowchart TD
    A[pygame.sprite.Sprite] --> B[CircleShape]
    A --> C[AsteroidField]
    B --> D[Player]
    B --> E[Asteroid]
    B --> F[Shot]
    C -. Spawns .-> E
    D -. Creates .-> F
    E -. Splits into smaller instances .-> E

    classDef input fill:#b9cde2,stroke:#8299b1,color:#182b3d
    classDef process fill:#d9e4ef,stroke:#8299b1,color:#182b3d
    classDef output fill:#c5ddd4,stroke:#82a99a,color:#183b30

    class A input
    class B,C process
    class D,E,F output
```

Solid arrows represent inheritance from a parent class to its subclasses. Dashed arrows represent object creation.

### Sprite group responsibilities

| Class | Updatable | Drawable | Asteroids | Shots |
| --- | :---: | :---: | :---: | :---: |
| Player | Yes | Yes | — | — |
| Asteroid | Yes | Yes | Yes | — |
| AsteroidField | Yes | — | — | — |
| Shot | Yes | Yes | — | Yes |

Groups hold references to the same instances, allowing the game loop to update and render objects without managing every instance individually.

## Requirements

- Python 3.13 (the project's pinned Python version).
- Pygame 2.6.1.
- [uv](https://docs.astral.sh/uv/) for Python environment and dependency management.
- A graphical desktop environment capable of opening a Pygame window.

## Usage

Clone the repository and navigate to the project root:

```bash
git clone https://github.com/synesei/asteroids.git
cd asteroids
```

Install the required dependencies and run the application:

```bash
uv sync --locked
uv run main.py
```

The application opens a 1280 × 720 game window. No manual virtual environment activation is required when using `uv run`.

### Controls

| Key | Action |
| --- | --- |
| W | Move forward |
| S | Move backward |
| A | Rotate left |
| D | Rotate right |
| Spacebar | Fire projectile |

Avoid incoming asteroids and destroy them using projectiles. A collision with an asteroid ends the game. Close the window to exit manually.

## Example Output

The application displays a graphical game window and reports initialisation information in the terminal:

```text
Starting Asteroids with pygame version: 2.6.1
Screen width: 1280
Screen height: 720
```

When the player collides with an asteroid:

```text
Game over!
```

Game-state snapshots and gameplay events are recorded locally in `game_state.jsonl` and `game_events.jsonl`. These generated files, along with the virtual environment, are excluded from version control.

## Verification

Development was accompanied by interactive gameplay testing and the Boot.dev CLI tests throughout the guided implementation.

Verification activities included:

- Python environment and dependency configuration.
- Game window initialisation and event handling.
- Frame-rate management and delta-time calculations.
- Player rendering, rotation and movement.
- Sprite group registration and management.
- Asteroid spawning and movement.
- Player and asteroid collision detection.
- Projectile creation, movement and firing cooldown.
- Asteroid destruction and splitting logic.
- Structured game-state and event logging.

The Boot.dev verification workflow uses generated logs to check game behaviour after an interactive run. A standalone automated test suite is not yet included.

## Learning Outcomes

This project provided practical experience with:

- Object-oriented programming and class design.
- Constructors, inheritance and parent initialisation using `super()`.
- Instance attributes, class attributes and object references.
- Encapsulation, abstraction, polymorphism and method overriding.
- Sprite groups and argument unpacking.
- Module organisation and separation of responsibilities.
- Two-dimensional vectors, rotation and velocity.
- Delta time, real-time simulation and game loops.
- Nested iteration, Boolean comparisons and collision detection.
- Guard clauses, timers and rate limiting.
- Object creation, group registration and object removal.
- Randomisation and procedural object generation.
- Python dependencies and reproducible project environments.
- Structured logging, testing, debugging and Git version control.

## Known Limitations

- The game has no scoring system, lives or progressive difficulty levels.
- Player movement is not constrained to the visible game area.
- Asteroids and projectiles are not explicitly removed when they travel off-screen.
- Collision detection uses circular hitboxes rather than exact rendered geometry.
- Projectile and asteroid collisions are checked using nested iteration; the same asteroid may be processed more than once within a frame if multiple projectiles overlap it.
- Visuals are limited to geometric outlines, with no audio or animation effects.
- A standalone automated test suite is not yet included.

## Future Development

Potential improvements may include:

- Independent reconstruction without AI assistance.
- Automated unit and integration testing.
- Off-screen object cleanup and improved collision handling.
- Screen wrapping or player boundary management.
- Scoring, lives and progressive difficulty.
- A game-over screen and restart functionality.
- Sound effects, visual effects and a heads-up display.
- Performance analysis and more efficient collision detection.
- Further architectural refinement and documentation.

The foundational implementation will be preserved through Git version history to document subsequent technical development.

## Attribution

Developed as a guided project through the [Boot.dev](https://www.boot.dev) curriculum, using [Pygame](https://www.pygame.org/) for graphics, input handling and sprite management.
