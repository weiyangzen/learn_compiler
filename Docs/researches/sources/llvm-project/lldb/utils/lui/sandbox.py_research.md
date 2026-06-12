# Research: sources/llvm-project/lldb/utils/lui/sandbox.py

## Purpose
Provides a standalone curses sandbox for experimenting with LUI window classes without starting LLDB. It creates sample titled and list windows and runs the base event loop.

## Important APIs/Data Structures
`SandboxUI` subclasses `cui.CursesUI`, constructs a `cui.ListWin` and several `cui.TitledWin` instances, and handles `q` to exit. `main(screen)` creates the event queue and UI.

## Control Flow
The curses wrapper calls `main`, which creates a queue and a `SandboxUI`. The UI splits the terminal into halves, populates a list window with sample items, registers windows in focus order, and delegates most events to the base class after checking for quit.

## Dependencies
Uses `curses`, `queue`, `sys`, and sibling `cui`. Imports `os` and `signal` are present but unused in the active code.

## Integration Points
This is a local development harness for the same `cui` primitives used by `lui.py`. It does not integrate with LLDB or the debugger driver.

## Risks
The code uses `/` for width and height division, producing floats on Python 3; curses window constructors generally expect integers. Several edit-line experiments are commented out, so the sandbox may not cover current UI behavior.

## Test/Build Signals
Manual execution is the signal: run under a terminal with curses support, verify the list and titled windows draw, focus navigation works via the base UI, and `q` exits.
