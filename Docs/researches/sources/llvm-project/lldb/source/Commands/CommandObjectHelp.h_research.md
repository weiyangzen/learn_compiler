# Research: sources/llvm-project/lldb/source/Commands/CommandObjectHelp.h

## Purpose
This header declares `CommandObjectHelp`, LLDB's parsed `help` command, including its shared unknown-command suggestion helper and option parsing state.

## Important APIs/Data Structures
`CommandObjectHelp` derives from `CommandObjectParsed`. It exposes `HandleCompletion`, static `GenerateAdditionalHelpAvenuesMessage`, and nested `CommandOptions`. `CommandOptions` derives from `Options` and tracks `m_show_aliases`, `m_show_user_defined`, and `m_show_hidden`.

## Control Flow
The header declares option parsing inline for simple flags: `-a` disables aliases, `-u` disables user-defined commands, and `-h` enables hidden commands. `OptionParsingStarting` resets defaults to show aliases and user-defined commands while hiding hidden commands.

## Dependencies
The header includes option parser and command object infrastructure. It references `Stream`, `CommandReturnObject`, `CompletionRequest`, `OptionDefinition`, and execution context types through LLDB headers.

## Integration Points
Other command implementations can call `GenerateAdditionalHelpAvenuesMessage` without depending on `CommandObjectHelp.cpp` internals. The command registry uses this class for the top-level `help` command.

## Risks
The option names are counterintuitive because `-a` and `-u` turn categories off from a default-on state. Any generated option-table changes must stay synchronized with the inline switch.

## Test/Build Signals
Build verifies generated help option definitions match the inline parser. Runtime signals include correct default help categories and correct behavior when toggling alias, user-defined, and hidden command visibility.
