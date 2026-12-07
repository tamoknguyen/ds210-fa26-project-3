# Project 3: Tic Tac Toe

**Author:** Tamok Nguyen

**GitHub username:** tamoknguyen

**Agent name for the tournament:** TN



### Getting started

You will write a Tic Tac Toe board, an agent that plays it by searching ahead, and a tournament that plays agents against each other. Run everything from this top folder:

```bash
cargo run -- human random                   # play against a random agent, 3x3
cargo run -- human minimax                  # play against your agent, once it exists
cargo run -- minimax greedy --board walls   # your agent against Greedy, 5x5 with walls
cargo run -- tournament --board walls       # everyone against everyone
cargo run --bin arena                       # your heuristics against each other
cargo run -- --help                         # the full list of options
```

Until you write the board, every one of these stops with `not yet implemented`.

### The files

```
src/board.rs        checkpoint 1. The board: moves, apply and undo, score, game over
src/minimax.rs      checkpoint 2, then 3. Your agent
src/tournament.rs   checkpoint 3. The round robin
tests/my_tests.rs   checkpoint 1. Your tests of the board
src/bin/arena.rs    checkpoint 3. A playground for pitting heuristics against each other

src/agent.rs        the Agent trait, and FirstMove, Random, Greedy, and Human
src/game.rs         plays one game between two agents, with a clock
src/layout.rs       starting boards: bigger, with or without walls
src/player.rs       X and O
src/main.rs         the command line
tests/cp1.rs, cp2.rs, cp3.rs   the checkpoint tests
```

**Change only those five files**, plus the writeup at the bottom of this one. Your agent has to compile against our copy of everything else when it enters the tournament, so anything you change outside `minimax.rs` won't come with it. The arena is a scratch pad and isn't graded.


### Running your tests

There is one test file per checkpoint, plus your own. Run them from this top folder:

```bash
cargo test --test cp1        # the board
cargo test --test my_tests   # your tests of the board
cargo test --test cp2        # Minimax on 3x3
cargo test --test cp3        # 5x5, the heuristic, and the round robin
cargo test                   # all of them
```

Add part of a test's name to run just the matching ones: `cargo test --test cp1 undo`.

**If a test hangs**, your search is looking too far ahead. Full minimax on a 5x5 board never finishes, which is what checkpoint 3's depth limit is for. Press Ctrl-C and run the one test on its own.

## Your writeup

Answer the questions from the project handout here, under the headings below. Leave the headings where they are, and leave everything above this line alone. Answers should be about 2-3 sentences per question unless the handout says otherwise.

**Write the answers yourself.** AI can help you understand a question, but the words here have to be yours. The AI citation at the end is required: what you used, for what, and how. If you used none, say so.

### 1. Clone or undo
- I cloned the board in one time in choose_move() and in search(), I applied apply_move() and undo() function to avoid cloning the board repeatedly which would use up a lot of memory.

### 2. One trait, many agents
- Each agent has its own struct that implements the Agent trait. Seperate structs help make adding agent easier due to the fact that adding an agent to a single struct with enum you would have to change enum and match statement

### 3. Why `Vec<Box<dyn Agent>>`
- Because different agents have varying sizes. Box stores each agent on the heap and lets the vector hold pointers to them. 
### 4. How big is the tree
- Measurements:
Board	Depth	Slowest X move
5×5	      2	    0.001s
5×5	      3	    0.025s
5×5	      4	    0.276s
7×7	      2	    0.009s
7×7	      3	    0.191s
7×7	      4	    7.270s (forfeited because above 1s)

### 5. Your heuristic
- My heuristic rewards two marks in a row with an empty third cell and accounts for completed runs.
- It did much better than the score-only heuristic in the arena as my depth-four heuristic won 44 games, drew 4, and lost 0. This would suggest heuristic quality made a particularly large difference.

### 6. Process
- Starting with score-only heuristic then changed to recognized open twos
- Further experimented with reducing search time + improving heuristics

### AI citation
- I used it to assist with answering questions, understanding the mathematical equations of count and debugging codes.cargo test