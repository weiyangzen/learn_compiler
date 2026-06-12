# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandAlias.h

## Purpose
Declares command aliases that expand user-facing shorthand into underlying command objects plus option/argument templates.

## Important APIs and Data Structures
`CommandAlias` wraps an underlying `CommandObject`, stores alias option arguments, validates alias state, reports raw-string and completion preferences, handles completions, exposes options, and marks itself as an alias/dash-dash command when appropriate.

## Control Flow
The command interpreter resolves an alias name, builds substituted command arguments from alias templates, and executes the underlying command object. Completion requests are delegated or adjusted through the alias.

## Dependencies
Depends on `CommandObject`, `Options`, completion request types, and LLDB command interpreter data structures.

## Integration Points
Integrated with command lookup, help, completion, user alias creation/removal, command history, and `CommandInterpreter::BuildAliasCommandArgs`.

## Risks
Alias substitution is sensitive to quoting, positional placeholders, and raw-versus-parsed command behavior. Incorrect completion forwarding can produce misleading suggestions.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
