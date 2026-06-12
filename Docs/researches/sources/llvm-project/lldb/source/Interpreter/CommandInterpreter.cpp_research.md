# Research: sources/llvm-project/lldb/source/Interpreter/CommandInterpreter.cpp

## Purpose
This file implements LLDB's central command interpreter. It owns built-in command registration, aliases, user commands, regex shorthands, command resolution, preprocessing, dispatch, command files, init files, completion, IO handling, transcript capture, interruption, and command statistics.

## Important APIs/Data Structures
Important APIs include `Initialize`, `LoadCommandDictionary`, `GetCommandSP`, `GetCommandSPExact`, `AddCommand`, `AddUserCommand`, `AddAlias`, `ResolveCommandImpl`, `HandleCommand`, `PreprocessCommand`, `PreprocessToken`, `HandleCommands`, `HandleCommandsFromFile`, `SourceInitFile*`, `HandleCompletion`, `GetIOHandler`, `RunCommandInterpreter`, `IOHandlerInputComplete`, `IOHandlerInterrupt`, `SaveTranscript`, and `GetStatistics`. State includes command, alias, user-command, and user-multiword maps; command history and repeat command; command-source nesting flags/directories; execution-context override stack; transcript storage; interpreter properties generated from `InterpreterProperties.td`; and command handling/interruption state.

## Control Flow
Initialization loads built-in command objects and then creates standard aliases such as `q`, `run`, `bt`, `p`, `po`, and many regex-backed shorthand commands. A command line enters `HandleCommand`, which records telemetry/transcript data, handles empty/comment/history-repeat input, resolves aliases and multiword commands through `ResolveCommandImpl`, preprocesses raw command backtick expressions, updates history/repeat state, extracts command arguments, sets diagnostic indent, and invokes `CommandObject::Execute`. Command-file execution wraps file input in an `IOHandlerEditline` with flags controlling echo, result printing, stop-on-error, stop-on-continue, and stop-on-crash behavior.

## Dependencies
This file depends on most LLDB command modules under `source/Commands`, core debugger/plugin/telemetry classes, host file/editline/thread utilities, interpreter option/property classes, target/process/thread/stop-info classes, LLVM path/format/json/telemetry utilities, and generated interpreter property includes.

## Integration Points
`Debugger` owns and drives the interpreter through IO handlers. Command objects register here and are resolved here before execution. Settings under `interpreter.*` control runtime behavior. Init files and `command source` use the same command-file path. Completion uses command maps and command-specific completion callbacks. Transcripts and telemetry consume command names, arguments, outputs, errors, and timings.

## Risks
Command resolution is complex because aliases, abbreviations, multiword commands, regex commands, raw input, GDB-format suffixes, and `--` option terminators interact. Init-file loading has security implications, especially current-directory `.lldbinit` handling. Execution-context overrides must be pushed and restored correctly to avoid commands using stale targets. Interruption logic must coordinate command execution, running processes, and script interpreters without leaving IO state inconsistent.

## Test/Build Signals
Relevant tests should cover built-in command lookup, alias expansion with positional arguments, ambiguous/invalid command diagnostics, regex shorthand expansion, raw command preprocessing, history repeat, completion, command-source flags, init-file policy, transcript saving, interrupt handling, and command statistics. Build signals include generated property include availability and successful linkage of all registered command object classes.
