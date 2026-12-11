# Linear Equation Solver

A small C++ console program that finds the slope and an intercept of the straight line through two points.

## What it does
Using two points, (x1, y1) and (x2, y2), it works out:
- **Slope**: m = (y2 − y1) / (x2 − x1)
- **Y-intercept**: b = y1 − m·x1
- **X-intercept**: −b / m

You choose which intercept to show from a small menu.

## Build and run
    g++ -o solver main.cpp
    ./solver

Then type `1` for the X-intercept or `2` for the Y-intercept. The result stays on screen for 10 seconds, then the screen clears.

## Example
With the built-in points (6, 14) and (10, 26):

    Slope         : 3.000
    X-intercept   : 1.333

## Notes
- The points are set in `main()`. Change them there to solve a different line.
- Uses `unistd.h` and `clear`, so it runs on Linux and macOS. On Windows, use WSL.
