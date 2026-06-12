# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandInterpreter.h

## Purpose
Declares LLDB's central command interpreter, including command dictionaries, aliases, execution options, IO handling, completion, help, history, transcripts, and quit behavior.

## Important APIs and Data Structures
`CommandInterpreterRunOptions` controls stop/echo/history/printing/repeat/threading behavior. `CommandInterpreterRunResult` stores result and error count. `CommandInterpreter` derives from `Broadcaster`, `Properties`, and `IOHandlerDelegate`, manages built-in/user/alias command maps, resolves and executes commands, sources files, handles completions/help, owns command history, tracks transcripts/statistics, and broadcasts interpreter events.

## Control Flow
Startup loads command dictionaries and init files. For each command line, preprocessing, alias/abbreviation resolution, execution-context selection, option parsing, command execution, output printing, history/transcript updates, and repeat-command state happen in order. Batch and file execution loop over the same single-command path with run-option stop conditions.

## Dependencies
Depends on debugger, IO handler, command alias/object/history, script interpreter, args, broadcasters/events/logging, completion, structured data, mutexes, stacks, maps, and target/platform context.

## Integration Points
This is the integration hub for LLDB's CLI, SB command APIs, scripted commands, IO handlers, help/completion systems, settings, transcripts, and debugger lifecycle.

## Risks
Risks include reentrant command execution, stale execution contexts, alias substitution bugs, deadlocks around command interruption, transcript privacy/size issues, and inconsistent batch stop conditions.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
