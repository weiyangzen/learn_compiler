# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Options.h

## Purpose
Defines LLDB command-line option parsing protocols, reusable option groups, and helpers for composing command options.

## Important APIs/Data Structures
`Options` owns getopt tables, seen/required/optional option sets, parsing/verification APIs, completion handling, and virtual `GetDefinitions`, `SetOptionValue`, and `OptionParsingStarting`. `OptionGroup` defines the reusable group interface. `OptionGroupOptions` composes groups, finalizes definitions, dispatches parse start/finish and option values back to source groups, and maps copied option definitions to original group indices. The header also defines `OptionArgElement`, `OptionArgVector`, and standardized parsing error helpers.

## Control Flow
Command code builds definitions, calls `BuildGetoptTable`/`Parse`, and each parsed option triggers `SetOptionValue`. Verification checks option-set compatibility. Completion parses partial args into option elements and dispatches argument completion. For grouped commands, `OptionGroupOptions` forwards lifecycle and parsed values to the owning group.

## Dependencies
Depends on `Args`, completion requests, `OptionDefinition`, `Status`, LLDB private declarations, LLVM `ArrayRef` and `StringRef`, and standard set/vector storage.

## Integration Points
This is the core interface between LLDB command objects and typed option groups. It also provides option parsing for aliases and completion, so it sits on the command interpreter hot path.

## Risks
Option definition indices, copied group definitions, and original group indices must remain synchronized. Required/optional option-set logic can reject valid command lines or accept invalid combinations if masks drift. Completion behavior must mirror parse behavior to avoid misleading users.

## Test/Build Signals
Build signals include all command objects compiling against the virtual interface. Runtime signals include command parsing tests, alias parsing, option-set validation errors, and tab-completion behavior.
