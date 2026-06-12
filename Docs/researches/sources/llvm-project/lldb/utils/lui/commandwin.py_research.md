# Research: sources/llvm-project/lldb/utils/lui/commandwin.py

## Purpose
Provides command input/history behavior for the LUI curses interface.

## Important APIs/Data Structures
History, CommandWin, cui.TitledWin, cui.CursesEditLine, lldb command interpreter APIs, tab completion callback.

## Control Flow
History tracks previous commands and navigation. CommandWin embeds an edit line, sends submitted text to the debugger command interpreter, records history, and displays output in the window.

## Dependencies
Depends on local cui module, curses, lldb Python API, and command-interpreter objects supplied by the driver.

## Integration Points
Connects keyboard input in the curses UI to LLDB command execution and completion.

## Risks
Prompt editing and command output share a curses window, so long input/output can affect scrolling. Completion behavior depends on LLDB Python API responses.

## Test/Build Signals
Runtime signals are executed commands, visible output, and history/completion navigation in the UI.
