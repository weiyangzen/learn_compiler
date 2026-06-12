# Research: sources/llvm-project/lldb/source/API/SBCommandInterpreter.cpp

## Purpose
`SBCommandInterpreter.cpp` exposes LLDB's command interpreter through the SB API. It supports command execution, completion, init-file sourcing, command registration, command override callbacks, transcripts, statistics, and command wrapper objects.

## Important APIs/Data Structures
`SBCommandInterpreter` stores a raw non-owning `CommandInterpreter *`. `CommandPluginInterfaceImplementation` adapts `SBCommandPluginInterface` to `CommandObjectParsed`. `SBCommand` wraps `CommandObjectSP`. Key APIs include `HandleCommand`, `HandleCommandsFromFile`, completion overloads, `GetProcess`, `GetDebugger`, init-file sourcing, `SetCommandOverrideCallback`, `GetStatistics`, `GetTranscript`, `AddMultiwordCommand`, `AddCommand`, and print callback registration.

## Control Flow
Command execution clears the `SBCommandReturnObject`, marks it non-interactive, optionally locks an override execution context, and delegates to `CommandInterpreter::HandleCommand`. Completion validates pointer bounds, builds a `CompletionRequest`, truncates matches, and inserts legacy element-zero common-prefix behavior. Command plugins execute by wrapping the private result as `SBCommandReturnObject` and inferring status if the plugin left it invalid.

## Dependencies
Dependencies include `CommandInterpreter`, `CommandObjectParsed`, `CommandObjectMultiword`, `CommandReturnObject`, `CompletionRequest`, `SBCommandReturnObject`, `SBExecutionContext`, `SBStringList`, `SBStructuredData`, `SBProcess`, and `SBDebugger`.

## Integration Points
This file is reached from `SBDebugger::GetCommandInterpreter`, debugger command handling, scripted or plugin commands, REPL/init flows, and tooling that uses command completion or transcript data.

## Risks
The wrapper is non-owning and becomes invalid if the debugger/interpreter is destroyed. Completion pointer arithmetic requires valid pointers into the same command-line buffer. `AddCommand` assumes a valid interpreter and backend pointer. Plugin callback ownership remains with the caller.

## Test/Build Signals
Tests should cover valid/invalid command execution, override execution contexts, command-file execution, completion edge cases, user command registration, plugin result status inference, transcripts/statistics JSON, and print callbacks.
