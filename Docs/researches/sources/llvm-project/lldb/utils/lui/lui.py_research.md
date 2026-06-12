# Research: sources/llvm-project/lldb/utils/lui/lui.py

## Purpose
Acts as the executable entry point for LLDB's curses-based LUI frontend. It initializes LLDB, creates the debugger driver, lays out the main UI windows, handles command-line target/core/attach options, and enters the curses event loop.

## Important APIs/Data Structures
`handle_args(driver, argv)` parses `--attach`, `--core`, target, and argument forms. `sigint_handler` terminates the debugger. `LLDBUI` subclasses `cui.CursesUI` and owns `StatusWin`, `CommandWin`, `SourceWin`, and `BreakWin`. `main(screen)` is the curses wrapper callback.

## Control Flow
Startup installs SIGINT handling, creates a queue, creates `lldb.SBDebugger`, wraps it in a debugger driver, constructs the UI, starts the driver, disables confirmation prompts, handles CLI arguments, then runs the event loop. UI events first check for global keys like F10 and a Ctrl-T demo path, then dispatch through the base curses UI.

## Dependencies
Depends on `curses`, `lldb`, `queue`, `signal`, `os`, `sys`, `optparse`, and sibling modules `debuggerdriver`, `cui`, `breakwin`, `commandwin`, `eventwin`, `sourcewin`, and `statuswin`.

## Integration Points
Connects the LLDB event producer to LUI's queue and window set. Source, breakpoint, command, and status windows all receive the shared driver and/or event stream through the base UI dispatch.

## Risks
`handle_args` references `ui` in the attach path even though only `driver` and `argv` are parameters, which is a likely runtime bug. Window sizing uses fixed command and breakpoint dimensions that may not fit small terminals. Ctrl-T hard-codes `a.out`, `main`, and `run` as a debug shortcut.

## Test/Build Signals
There is no local unit test. Practical validation requires launching through `curses.wrapper`, creating or attaching to a target, observing LLDB events, and confirming F10 termination and source/breakpoint display updates.
