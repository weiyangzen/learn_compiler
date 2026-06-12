# Research: sources/llvm-project/lldb/source/Commands/Options.td

## Purpose
Defines LLDB command option metadata in TableGen form for many commands, including the process and watchpoint commands covered by this work item. It is the source for generated `CommandOptions.inc` tables.

## Important APIs/Data Structures
Uses TableGen records derived from classes in `OptionsBase.td`: `Option`, `Group`, `Groups`, `GroupRange`, `Required`, `Arg`, `OptionalArg`, `EnumArg`, `OptionalEnumArg`, `Completion`, `Completions`, `Validator`, and `Desc`. The relevant generated tables include `g_process_launch_options`, `g_process_attach_options`, `g_watchpoint_list_options`, `g_watchpoint_ignore_options`, `g_watchpoint_modify_options`, `g_watchpoint_command_add_options`, and `g_watchpoint_delete_options`.

## Control Flow
The file is declarative. `let Command = "..."` scopes option definitions to command names. The LLDB TableGen backend converts records into C++ `OptionDefinition` arrays that command implementations include by defining `LLDB_OPTIONS_<command_key>` before `#include "CommandOptions.inc"`.

## Dependencies
Depends on `OptionsBase.td` for the record classes and on the LLDB TableGen command-option generator. Runtime C++ implementations must switch on the short options declared here.

## Integration Points
Process attach/launch option groups consume the process blocks. Watchpoint command files consume watchpoint blocks. Help text, option grouping, required arguments, argument types, enum validation, completion kinds, and validators originate here.

## Risks
Any mismatch between a TableGen short option and the C++ `SetOptionValue` switch leads to unimplemented-option paths or ignored behavior. Usage groups define valid option combinations, so group mistakes can alter CLI compatibility. The checked snippet around the `process attach` and nearby type-option blocks appears structurally suspicious, which would be a generation/build risk if present in the active source.

## Test/Build Signals
The primary build signal is successful generation of `CommandOptions.inc` and successful compilation of every command file that includes a generated table. Behavioral tests should verify help output, required argument enforcement, option grouping conflicts, enum parsing, completion metadata, and every process/watchpoint option handled in C++.
