# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_TAG_variable-DW_AT_const_value.s

## Purpose
This assembly test verifies LLDB can evaluate a `DW_TAG_variable` represented solely by `DW_AT_const_value`.

## Important APIs/Data Structures
The DWARF describes `static const long magic64` with type `const long int` and signed-data constant value `0xed9a924c00011151`.

## Control Flow
`llvm-mc` assembles the Linux object, LLDB evaluates `expression/x magic64`, and FileCheck matches the hexadecimal constant.

## Dependencies
It requires x86_64 Linux assembly, LLDB expression evaluation, and FileCheck.

## Integration Points
The test exercises global variable lookup and expression materialization for const-value DIEs without runtime storage.

## Risks
Signed LEB128 decoding and 64-bit constant preservation are the main pitfalls. Treating the variable as locationless would make expression evaluation fail.

## Test and Build Signals
Success is `(const long) $0 = 0xed9a924c00011151`.
