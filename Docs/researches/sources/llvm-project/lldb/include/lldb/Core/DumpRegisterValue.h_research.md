# Research: sources/llvm-project/lldb/include/lldb/Core/DumpRegisterValue.h

## Purpose
`DumpRegisterValue.h` declares a single utility for printing a register's current value with optional name prefixes, formatting, alignment, execution-context assistance, and register flag decoding.

## Important APIs/Data Structures
`DumpRegisterValue` accepts a `RegisterValue`, output `Stream`, `RegisterInfo`, prefix toggles for canonical and alternate names, an `lldb::Format`, an optional right-alignment column, optional `ExecutionContextScope`, optional flag printing, and optional `TargetSP`.

## Control Flow
Callers resolve a register and value elsewhere, then invoke this formatter. The function prints prefixes if requested, formats the raw register payload according to the requested display format, and can decode register fields when `print_flags` is true and a target is supplied.

## Dependencies
The header depends on `RegisterValue`, `RegisterInfo`, `Stream`, `ExecutionContextScope`, `TargetSP`, and LLDB format enums.

## Integration Points
This is the value counterpart to `DumpRegisterInfo`. It is used by register commands, stop-context displays, and any API path that needs consistent textual register output.

## Risks
The comment states that flag printing requires a non-null `target_sp`; callers that set `print_flags` without a target should expect missing or failed field decoding. Alignment defaults to no alignment, which can alter command output if callers forget to pass a stable width.

## Test/Build Signals
Tests should cover name/alt-name prefixes, multiple formats, alignment, execution-context-aware formatting, and flag decoding with and without a target. Build failures typically indicate changes in register or target smart-pointer typedefs.
