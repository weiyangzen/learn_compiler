# Research: sources/llvm-project/lldb/source/Commands/CommandObjectHelp.cpp

## Purpose
This file implements LLDB's `help` command. It prints general command help, detailed help for a command path, command argument help, ambiguity diagnostics, and additional suggestions for unknown commands.

## Important APIs/Data Structures
`CommandObjectHelp` derives from `CommandObjectParsed`. Its nested `CommandOptions` uses generated `g_help_options` and controls whether aliases, user-defined commands, and hidden commands are shown. The implementation uses `CommandInterpreter`, `CommandObject`, `CommandAlias`, `StringList`, `StreamString`, `Args`, and `CompletionRequest`.

## Control Flow
`GenerateAdditionalHelpAvenuesMessage` writes a standard unknown-command message with optional `apropos` and `type lookup` suggestions. `DoExecute` branches on argument count. With no arguments, it builds a command-type mask and asks the interpreter for general help. With arguments, it resolves the first command, walks subcommands through multiword command objects, resolves aliases to underlying commands when needed, handles ambiguous matches, and prints detailed help via `GenerateHelpText`.

If the first token does not resolve to a command, the command reports possible completions, checks whether the token names a command argument type, or emits the standard unknown-command help message. Completion delegates to top-level interpreter completion for the first token and to the resolved command's completion for later tokens.

## Dependencies
The command depends on the interpreter's command maps, alias map, command argument metadata, generated help option definitions, and completion infrastructure.

## Integration Points
`CommandObjectCommandsDelete` calls `GenerateAdditionalHelpAvenuesMessage` for unknown command diagnostics, so this file provides shared user-facing guidance. The help command is also the main introspection surface for built-in, alias, user-defined, user multiword, and hidden command categories.

## Risks
Alias abbreviation handling is subtle: exact alias lookup is not enough, so the implementation asks for an alias full name to explain abbreviated aliases. Ambiguous subcommands must avoid printing misleading detailed help. Option defaults hide or show command categories, so changes affect user discoverability.

## Test/Build Signals
Tests should cover general help option flags, command help, multiword subcommand help, alias expansion notes, ambiguous command names, unknown command suggestions, command-argument help, and completion delegation. Build requires `LLDB_OPTIONS_help` to define the expected short options.
