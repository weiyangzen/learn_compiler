# Research: sources/llvm-project/lldb/utils/lui/breakwin.py

## Purpose
Implements a curses list window for displaying and manipulating LLDB breakpoints in the LUI interface.

## Important APIs/Data Structures
BreakWin, cui.ListWin, lldb.SBBreakpoint events, target.GetBreakpointAtIndex, breakpoint enable/delete/toggle operations, lldbutil helpers.

## Control Flow
The window refreshes when breakpoint events arrive, handles keypresses to delete, toggle, or show details for the selected breakpoint, and delegates navigation to ListWin.

## Dependencies
Depends on local cui module, curses, lldb Python API, lldbutil, and re.

## Integration Points
Part of the LLDB curses UI, connected to DebuggerDriver events and target breakpoint state.

## Risks
It assumes selected list index corresponds to target breakpoint index. UI behavior depends on asynchronous SBEvent delivery and current target validity.

## Test/Build Signals
Runtime signals are visible list updates and breakpoint state changes in the LUI.
