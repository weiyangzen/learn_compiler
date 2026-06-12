# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_const_value-bitfields.s

## Purpose
This Mach-O x86_64 assembly test verifies that LLDB can display a constant variable whose `DW_AT_const_value` represents a union with bitfield members.

## Important APIs/Data Structures
The synthetic DWARF describes union `U` with raw unsigned storage and anonymous bitfield structure members `a` through `f`, plus a `constant` variable with `DW_AT_const_value` set to `0x64A40101` and type adjusted to `U`.

## Control Flow
`llvm-mc` assembles the Mach-O object, LLDB runs `target variable constant`, and FileCheck matches both the raw value and decoded bitfield values.

## Dependencies
It depends on x86_64 Apple Mach-O assembly support, LLDB target variable rendering, and FileCheck.

## Integration Points
The test exercises DWARFExpression-backed constant data, ValueObjectVariable formatting, union display, and bitfield extraction from constant bytes rather than process memory.

## Risks
Bitfield layout is ABI-sensitive, and the assembly was hand-reduced from optimized Clang output. Changes in LLDB's union or anonymous-member formatting can require updates.

## Test and Build Signals
Success is `(U) constant` with `raw = 1688469761` and decoded fields `(a = 1, b = 1, c = 36, d = 2, e = 36, f = 1)`.
