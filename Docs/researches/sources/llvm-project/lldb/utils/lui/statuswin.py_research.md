# Research: sources/llvm-project/lldb/utils/lui/statuswin.py

## Purpose
Implements the one-line LUI status bar. It displays shortcut hints and updates the right side of the bar with LLDB process state names.

## Important APIs/Data Structures
`StatusWin` subclasses `cui.TextWin`, initializes `self.keys`, overrides `draw`, and handles LLDB process events in `handleEvent`.

## Control Flow
Drawing writes each shortcut key in reverse video followed by its label, then delegates to the base text window. Event handling ignores raw key events, but for `lldb.SBEvent` process events it reads the process state, converts it with `lldbutil.state_type_to_str`, clears the line, and writes the status near the right edge.

## Dependencies
Depends on `lldb`, `lldbutil`, `cui`, and `curses`.

## Integration Points
Created by `LLDBUI` as the bottom row. It receives the same event stream as other windows and is tied to `lldbutil` for stable status text.

## Risks
The constructor accepts `h` but calls `cui.TextWin` without passing it, so it assumes that base class signature. Very narrow terminals can produce a negative x coordinate for long statuses.

## Test/Build Signals
Manual LUI runs should show F3/F10 hints and update the state text as the inferior launches, stops, runs, exits, or detaches.
