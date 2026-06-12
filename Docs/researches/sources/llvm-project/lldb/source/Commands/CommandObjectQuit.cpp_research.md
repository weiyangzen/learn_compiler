# Research: sources/llvm-project/lldb/source/Commands/CommandObjectQuit.cpp

## Purpose
Implements LLDB's `quit [exit-code]` command, including optional confirmation when quitting would detach from or kill live debugged processes.

## Important APIs/Data Structures
- `CommandObjectQuit` derives from `CommandObjectParsed`.
- `ShouldAskForConfirmation(bool &is_a_detach)` scans all debuggers, targets, and processes.
- `CommandInterpreter::SetQuitExitCode` records an optional driver exit code.
- `CommandInterpreter::eBroadcastBitQuitCommandReceived` notifies the driver that quit was requested.

## Control Flow
Construction defines an optional unsigned integer argument. Execution first checks whether prompt-on-quit is enabled and whether any live process requests warning. It then rejects more than one argument, parses an optional integer exit code, asks the interpreter whether custom exit codes are allowed, broadcasts the quit event, and returns `eReturnStatusQuit`.

## Dependencies
Uses `CommandInterpreter`, `CommandReturnObject`, `Debugger`, `TargetList`, `Target`, `Process`, and `StreamString`. It relies on process policies `WarnBeforeDetach` and `GetShouldDetach` to phrase confirmation.

## Integration Points
The command interacts with every debugger instance, not just the current interpreter context, so global LLDB shutdown can warn about live processes across sessions. The broadcast event is the handoff to the outer driver loop.

## Risks
Confirmation behavior depends on process state and detach policy at quit time. Exit-code parsing uses integer autodetection, so invalid text fails before broadcasting quit. Some drivers can reject custom exit codes, which must be reported without quitting.

## Test/Build Signals
Tests should cover no-argument quit, valid and invalid exit-code parsing, drivers that reject exit codes, prompt cancellation, detach-versus-kill prompt wording, and no prompt when prompt-on-quit is disabled or no warned live processes exist.
