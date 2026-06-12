# Research: sources/llvm-project/lldb/source/Interpreter/CommandAlias.cpp

## Purpose
Implements LLDB command aliases: parsing alias-time option/argument fragments, forwarding behavior to underlying commands, generating alias expansion help, detecting dash-dash aliases, desugaring nested aliases, and help fallback.

## Important APIs/Data Structures
Important pieces are `ProcessAliasOptionsArgs`, `CommandAlias` constructor, `WantsRawCommandString`, `WantsCompletion`, completion forwarding methods, `GetOptions`, `GetAliasExpansion`, `IsDashDashCommand`, `IsNestedAlias`, `Desugar`, `SetHelp`, `SetHelpLong`, `GetHelp`, and `GetHelpLong`. Alias arguments are stored in `OptionArgVectorSP`.

## Control Flow
The constructor calls `ProcessAliasOptionsArgs`, which uses the underlying command's `Options` to parse alias options, verify partial options, and store remaining raw or split arguments. Valid aliases copy the underlying command's argument metadata. Most command behavior is forwarded to the underlying command; `Execute` is unreachable because aliases are desugared before execution. `Desugar` recursively expands nested aliases by appending option vectors, with a FIXME for slot-filling aliases.

## Dependencies
Depends on `CommandInterpreter`, `CommandObject`, `CommandReturnObject`, `Options`, `Args`, `StreamString`, LLVM append/error/format helpers, and LLDB logging.

## Integration Points
Used by the command interpreter when users define or invoke command aliases. It connects alias syntax to the same option parsing and completion machinery used by real commands.

## Risks
Constructor parse errors are logged but not propagated, leaving an invalid alias object pathway. Nested alias desugaring appends option lists and explicitly does not handle aliases that fill argument slots in the underlying alias. Dash-dash detection caches a lazy value and must account for nested aliases. Raw-command aliases store remaining text differently than structured command aliases.

## Test/Build Signals
Tests should cover alias option parsing, raw-command aliases, completion forwarding, help expansion, dash-dash aliases, nested alias desugaring, invalid option logging, and custom help fallback. Build signals are interpreter library linkage and option parser APIs.
