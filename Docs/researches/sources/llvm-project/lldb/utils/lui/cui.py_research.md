# Research: sources/llvm-project/lldb/utils/lui/cui.py

## Purpose
Defines reusable curses UI primitives for the LLDB LUI, including windows, list navigation, event loop, input thread, and edit-line behavior.

## Important APIs/Data Structures
CursesWin, TextWin, TitledWin, ListWin, InputHandler, CursesUI, CursesEditLine, curses key constants, curses.ascii.

## Control Flow
CursesUI initializes colors and an input thread, draws focused/unfocused windows in an event loop, routes integer key events and non-key events to windows, and handles focus cycling. CursesEditLine manages prompt drawing, text insertion/deletion, cursor movement, history, and callbacks.

## Dependencies
Depends on Python curses, curses.ascii, and threading.

## Integration Points
Used by LUI-specific windows such as breakpoint, command, and event windows as their common UI foundation.

## Risks
The code uses Python division in cursor math and may be sensitive to Python version semantics. Curses drawing catches bottom-right write errors in list windows but other drawing paths can still raise.

## Test/Build Signals
Runtime signals are interactive screen updates, focus changes, list selection behavior, and callback invocation from edit-line events.
