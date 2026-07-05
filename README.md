NUMBER GUESSING GAME : CLOUDEXIFY C++ INTERNSHIP, PROJECT 1
===========================================================

Name: MUHAMMAD FAHAD
Registration Number: CX-INT-2026-CPP-0069

FEATURES
--------

- Full menu system: Play Game, View Leaderboard, View Statistics,
  How To Play, Exit

- Three difficulty levels, each with its own range and attempt limit:
    Easy   - 1-50,  10 attempts
    Medium - 1-100, 8 attempts
    Hard   - 1-200, 6 attempts
  (Limits are tuned close to the minimum guesses an optimal binary
  search needs, so Hard is genuinely harder, not just bigger numbers.)

- Too High / Too Low hints, plus a Warmer / Colder indicator comparing
  each guess to your previous one

- Maximum attempts per game - run out and it's a loss, not an
  infinite loop

- Top 3 leaderboard per difficulty, saved to leaderboard.txt, tagged
  with player name

- Win/loss and streak statistics, saved to stats.txt and persisted
  across every run

- Play again option (y/n) after each round

- Robust input validation - typing letters or an out-of-range number
  shows an error and does not count as an attempt (no crashes, no
  infinite loops)

- Colored console output, with an ENABLE_COLORS flag to disable it if
  your terminal doesn't support ANSI colors

- Attempts-remaining countdown that changes color (green, yellow,
  red) as attempts run low

- Elapsed time shown per round, and a terminal bell on a correct
  guess

FILES
-----

guess_game.cpp   - Main source code
leaderboard.txt  - Auto-created on first win; stores top 3 scores
                   per difficulty
stats.txt        - Auto-created on first game; stores win/loss/
                   streak history

Both .txt data files are generated automatically the first time you
play. You don't need to create them yourself.

HOW TO RUN
----------

Windows (Visual Studio):
1. Create a new Empty C++ Project, add main.cpp to Source
   Files.
2. Build (Ctrl+Shift+B) and Run (F5 or Ctrl+F5).

Windows / Linux / Mac (command line):
    g++ -std=c++17 -o main main.cpp
    ./main (or main.exe on Windows)

HOW TO PLAY
-----------

1. Enter your name when prompted.
2. From the main menu, choose 1. Play Game.
3. Pick a difficulty.
4. Type a number for each guess. You'll get Too HIGH / Too LOW
   feedback, plus a Warmer/Colder hint from your second guess
   onward.
5. Guess the number before you run out of attempts to win - your
   score is saved automatically if it makes the top 3 for that
   difficulty.
6. Check View Leaderboard and View Statistics from the main menu
   anytime.
