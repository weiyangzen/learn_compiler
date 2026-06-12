# Research: sources/llvm-project/lldb/source/Commands/CommandObjectMultiword.cpp

## Purpose

`CommandObjectMultiword.cpp` implements LLDB's generic multiword command container and proxy forwarding behavior. It is the shared dispatch layer used by command families such as `log`, `memory`, `platform`, and `plugin`.

## Important APIs and Data Structures

- `CommandObjectMultiword` derives from `CommandObject` and stores subcommands in `m_subcommand_dict`.
- Lookup APIs include `GetSubcommandSPExact()`, `GetSubcommandSP()`, and `GetSubcommandObject()`.
- Mutation APIs include `LoadSubCommand()`, `LoadUserSubcommand()`, and `RemoveUserSubcommand()`.
- Execution/help/completion APIs include `Execute()`, `GetSubcommandsHintText()`, `GenerateHelpText()`, `HandleCompletion()`, and `GetRepeatCommand()`.
- `CommandObjectProxy` forwards most command-object APIs to a dynamic `GetProxyCommandObject()` target and reports `"command is not implemented"` when no proxy is available.

## Control Flow

`CommandObjectMultiword::Execute()` tokenizes the incoming command line with `Args`. With no arguments, it emits help. With a first token, it resolves the token against the subcommand map, accepting exact matches or a single partial match. On success it shifts the subcommand off the `Args` object and invokes the selected subcommand's `Execute()` with the remaining command string. On failure it reports either ambiguity with possible completions or an invalid-subcommand message with a short list of valid subcommands.

Completion mirrors execution. At cursor index zero, it completes subcommand names and, when the first argument is an exact completed subcommand with more arguments present, forwards completion to that subcommand. At later cursor positions, it resolves the first argument, shifts request arguments, and delegates. Repeat commands recursively walk down the current argument list to the selected subcommand.

User subcommands are only accepted in user command containers, are marked as user commands, and may replace existing user commands only when `can_replace` permits it. Removal verifies existence, user-command status, and whether the caller expects a multiword or non-multiword command.

`CommandObjectProxy` obtains a current proxy command for every forwarded operation. If present, options, help, syntax, multiword lookup, command loading, completion, repeat handling, and execution delegate to it; otherwise it falls back to base behavior or emits an unsupported error.

## Dependencies

This file depends on the interpreter command framework, `CommandInterpreter`, `CommandReturnObject`, `Options`, `Args`, `StringList`, LLVM `Error`, and shared ownership through `CommandObjectSP`. It uses command-map helper functions from the base command object implementation.

## Integration Points

Every multiword built-in command in this work item relies on this dispatch logic. It also supports user-defined command containers and proxy commands, so changes here affect built-in commands, aliases/proxies, help output, tab completion, and repeat-command behavior across the interpreter.

## Risks

Partial-match semantics can create ambiguity when new subcommands share prefixes. `LoadSubCommand()` asserts interpreter identity, so command objects must not be shared across interpreters. `Execute()` shifts a local `Args` object but passes the remaining command string to the subcommand; this relies on `Args::Shift()` maintaining the backing string expected by `GetArgumentVector()`/`GetCommandString()` behavior. User subcommand replacement must not allow built-ins to be overwritten accidentally.

## Test/Build Signals

Build signals include successful compilation against command-map and proxy declarations in `CommandObjectMultiword.h`. Behavioral signals include help on bare multiword commands, exact and unique-prefix subcommand execution, ambiguity diagnostics, invalid-subcommand hints, subcommand completion, forwarded completion after a completed first token, user subcommand add/remove errors, repeat-command delegation, and proxy fallback behavior when no target command exists.
