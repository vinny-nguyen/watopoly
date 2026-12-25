# CS246 Final Project: Watopoly

**Watopoly** is a multiplayer Monopoly-style board game inspired by the University of Waterloo. It recreates the structure of classic Monopoly using Waterloo locations, academic buildings, residences, gyms, and university-specific events.

Built in C++20 as a University of Waterloo CS246 course project.

**Final grade:** 95.8%

## Source Availability

The source code is not publicly available due to University of Waterloo academic policies. Though I'd be more than willing to provide the source code upon request.

## Overview

Watopoly supports 2–6 players across a 40-square board. Players move around the board using dice, purchase properties, collect rent, manage assets, trade with opponents, and compete until only one player remains solvent.

The objective is to be the final active player while managing cash, property ownership, improvements, mortgages, and bankruptcy.

<img width="654" height="915" alt="image" src="https://github.com/user-attachments/assets/9c22b8c1-b4e4-4f95-bbaa-e4fd572d7de1" />

## Features

### Board and Players

- 40-square Waterloo-themed board
- 28 purchasable properties
- 8 distinct monopoly groups
- 8 selectable player pieces
- 2–6 human players
- ASCII board rendering
- Property ownership and improvement displays
- Automatic OSAP collection when passing or landing on Collect OSAP
- Three-consecutive-doubles rule sending a player to DC Tims Line
- Final winner detection

### Property Types

- 22 academic properties
- 4 residences
- 2 gyms
- Up to 5 improvements per academic property
- Dynamic rent for academic properties, residences, and gyms
- Doubled academic rent when a player owns every property in a monopoly
- Gym rent based on a separate two-dice roll and number of gyms owned
- Residence rent based on the number of residences owned
- Mortgage and unmortgage mechanics
- Restrictions preventing trade or improvement conflicts

### Multiplayer Mechanics

- Property purchasing
- Open property auctions
- Cash and property trades
- Improvement purchasing and selling
- Mortgage and unmortgage transactions
- Debt resolution
- Bankruptcy to the bank or another player
- Monopoly ownership checks
- Player asset inspections
- Complete-board status inspections
- Turn and doubles handling
- Bankruptcy state for removed players

### Waterloo-Specific Squares

- Collect OSAP
- Tuition
- DC Tims Line
- Go to Tims
- Goose Nesting
- SLC
- Needles Hall
- Coop Fee
- Waterloo residences
- Waterloo gyms

### Random Events

Randomness is generated using:

- `std::mt19937`
- `std::uniform_int_distribution`

The random system controls:

- Two-die movement
- Gym usage rolls
- SLC card effects
- Needles Hall card effects
- Roll Up the Rim cup opportunities

An optional `-seed` command-line argument produces reproducible random events for testing.

A testing mode also supports manually supplied dice values, allowing deterministic validation of movement and game-rule scenarios.

## Save and Load

Games can be saved to disk and restored later.

Saved state includes:

- Active players
- Player names and pieces
- Cash balances
- Roll Up the Rim cup counts
- Board positions
- DC Tims Line state
- Turn count within DC Tims Line
- Property ownership
- Mortgage state
- Academic improvement counts
- Extra unmortgage fees

Loading validates saved data to reject invalid:

- Player counts
- Player names
- Player pieces
- Board positions
- Property ownership
- Mortgage and improvement combinations
- Improvement counts
- DC Tims Line states
- Roll Up the Rim cup totals
- Monopoly improvement states

## Command-Line Interface

| Command | Purpose |
|---|---|
| `roll` | Roll both dice and move |
| `next` | End the current turn |
| `trade` | Offer cash or property to another player |
| `improve` | Buy or sell property improvements |
| `mortgage` | Mortgage an owned property |
| `unmortgage` | Restore a mortgaged property |
| `assets` | View the current player's assets |
| `all` | View every active player's assets |
| `save` | Save the complete game state |
| `bankrupt` | Declare bankruptcy while resolving a debt |
| `pay` | Leave DC Tims Line by paying |
| `cup` | Leave DC Tims Line using a Tims cup |

<img width="527" height="132" alt="image" src="https://github.com/user-attachments/assets/893a1928-050d-4d0f-9362-41a49013d601" />

## Command-Line Options

- `-testing` enables manually controlled dice inputs
- `-seed <number>` provides reproducible random events
- `-load <file>` loads a previously saved game

## Architecture

The implementation uses object-oriented C++ and C++20 modules.

### Core Components

- **Game** — manages turns, commands, auctions, trades, bankruptcy, persistence, and random events
- **Board** — stores all 40 squares and handles monopoly and property queries
- **Player** — stores player money, position, piece, Tims cups, and bankruptcy state
- **Square** — abstract base class for every board square
- **PropertySquare** — common abstraction for purchasable properties
- **Academic** — property type with monopoly groups and improvements
- **Residence** — property type with ownership-based rent
- **Gym** — property type with dice-based rent
- **Dice** — stores two-die roll state
- **MonopolyGroup** — distinguishes the eight property sets

Polymorphic square types allow the game to identify and handle property and non-property encounters through virtual operations. `std::unique_ptr` and STL containers manage square and player lifetimes.

## Technical Highlights

- C++20 modules
- Object-oriented inheritance and polymorphism
- Runtime polymorphic dispatch with `dynamic_cast`
- `std::unique_ptr` and STL containers
- `std::mt19937` reproducible random-number generation
- `std::uniform_int_distribution` for bounded random events
- Seeded and deterministic testing support
- Text-file save/load serialization
- Input and game-state validation
- Custom ASCII board rendering
- Turn, debt, auction, trade, mortgage, and bankruptcy handling
- Dynamic property rent calculations
- Bankruptcy and asset-transfer logic

## Example Game Flow

1. 2–6 players enter names and select unique pieces.
2. Every player starts with $1500.
3. Players take turns rolling two dice.
4. Landing on a square triggers the corresponding property or event.
5. Players may buy, rent, trade, improve, mortgage, or liquidate assets.
6. Rolling doubles grants another turn.
7. Three consecutive doubles send a player to DC Tims Line.
8. Bankruptcy removes a player from the game.
9. The final remaining active player wins.

## Project Information

- **Project:** Watopoly
- **Course:** University of Waterloo CS246 — Object-Oriented Software Development
- **Language:** C++
- **Standard:** C++20
- **Interface:** Command-line application
- **Players:** 2–6
- **Board Size:** 40 squares
- **Properties:** 28
- **Final Grade:** 95.8%

## Author
Vincent Nguyen
