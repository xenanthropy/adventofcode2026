# adventofcode2026
My solutions to the AoC'26 puzzles.

Decided to use Algol 68 to solve this year's advent in order to challenge myself
with a new programming language (new for me, at least).

All solutions are written with GCC's Algol 68 frontend (`ga68`) in mind.

To build the solutions, just compile each day like you would (most) any other GCC-frontend language:
```Bash
ga68 src/day#.a68 -o day#

# and to run each day...
./dayX
```

or just run `make` in the root directory to build all at once.
