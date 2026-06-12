# Research: sources/llvm-project/lldb/source/Commands/CommandObjectRegister.cpp

## Purpose
Implements LLDB's `register` multiword command for reading, writing, and describing registers in the selected frame/register context.

## Important APIs/Data Structures
- `CommandObjectRegisterRead`, `Write`, and `Info` implement subcommands.
- `RegisterContext`, `RegisterInfo`, `RegisterSet`, and `RegisterValue` are the core register APIs.
- `OptionGroupFormat` controls display format for `register read`.
- `OptionValueArray` and `OptionValueBoolean` store read options for selected sets, all sets, and alternate names.
- `DumpRegisterValue` and `DumpRegisterInfo` format values and metadata.

## Control Flow
`register read` either dumps requested register sets or individual register names. Individual names accept an optional leading `$`, read values from `RegisterContext`, print formatted values, and resolve pointer-sized integer registers to loaded addresses when possible. `register write` requires exactly a register name and value, parses the value via `RegisterValue::SetValueFromString`, writes it through `RegisterContext`, and flushes the thread afterward. `register info` requires one name and prints register metadata. The multiword constructor registers `read`, `write`, and `info`.

## Dependencies
Uses debugger and command interpreter infrastructure, option groups, `ExecutionContext`, `Process`, `Thread`, `RegisterContext`, `SectionLoadList`, `DataExtractor`, and core dump formatting helpers.

## Integration Points
The command requires a frame and register context, tying it to the selected thread/frame. Register completion integrates through LLDB's common completion callbacks. Address resolution in `read` connects register values to target load-address descriptions.

## Risks
Register availability differs by target, thread state, core-file completeness, architecture, and debug server. Writing a register invalidates cached frame/thread state and must flush thread data. Option combinations such as `--all` or `--set` with explicit register names are rejected to avoid ambiguous output.

## Test/Build Signals
Tests should cover reading all registers, selected sets, invalid set indexes, explicit names with and without `$`, alternate names, custom formats, unavailable registers, writing valid and invalid values, thread flush after write, and metadata output from `register info`.
