# Research: sources/llvm-project/lldb/source/Commands/CommandObjectWatchpointCommand.cpp

## Purpose
Implements `watchpoint command`, the subcommand family for adding, deleting, and listing debugger commands or script callbacks that run when a watchpoint is hit.

## Important APIs/Data Structures
Defines `CommandObjectWatchpointCommandAdd`, `CommandObjectWatchpointCommandDelete`, `CommandObjectWatchpointCommandList`, and `CommandObjectWatchpointCommand`. Uses `WatchpointOptions`, `WatchpointOptions::CommandData`, `WatchpointOptions::CommandBaton`, `IOHandlerDelegateMultiline`, `ScriptInterpreter`, `CommandInterpreterRunOptions`, and shared `VerifyWatchpointIDs`.

## Control Flow
`add` parses one-liner/script/function options, validates watchpoint IDs, and either installs an LLDB-command callback or delegates to a script interpreter. Interactive command entry is collected through an IO handler ending with `DONE`. The callback reconstructs an `ExecutionContext`, runs stored commands through the debugger's command interpreter, and flushes immediate streams. `delete` clears callbacks from selected watchpoints. `list` prints callback baton descriptions for selected watchpoints. The multiword object registers `add`, `delete`, and `list`.

## Dependencies
Depends on watchpoint and stoppoint callback infrastructure, IO handler support, command interpreter execution, script interpreter creation, option parsing, stream files, and `CommandOptions.inc` generated from `Options.td`.

## Integration Points
Instantiated from `CommandObjectWatchpoint.cpp` as the `watchpoint command` subcommand. Callback data is stored on each `WatchpointOptions` object and later invoked by breakpoint/watchpoint stop handling.

## Risks
Callback execution runs user commands during stop handling, so `stop-on-error`, command history suppression, output stream routing, and `continue` behavior are important. Script language fallback uses the debugger's default language when a function name is supplied. Missing or invalid watchpoint IDs are mostly skipped unless they equal the invalid sentinel. The checked-in snippet contains a duplicated error append line, which is a low-level quality signal.

## Test/Build Signals
Build requires the generated `g_watchpoint_command_add_options` table and script interpreter declarations. Tests should cover one-liner LLDB commands, interactive command entry, Python-function callbacks, callback listing, deletion, invalid IDs, and command failure with `--stop-on-error` true/false.
