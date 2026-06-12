# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_location-DW_AT_const_value.s

## Purpose
This test ensures LLDB correctly handles class-level static constexpr-style variables where declarations carry `DW_AT_const_value` and definitions carry `DW_AT_location`.

## Important APIs/Data Structures
The assembly defines `A::x` and `A::y` in `.rodata`, a structure `A`, const int member declarations with `DW_AT_const_value`, and variable definition DIEs using `DW_AT_specification`, `DW_AT_location`, and linkage names. One abbreviation deliberately orders location before specification.

## Control Flow
`llvm-mc` assembles the object, LLDB runs `target variable A::x A::y`, and FileCheck expects both constants to print from their concrete locations.

## Dependencies
The test requires x86_64 Linux assembly, LLDB variable lookup, and FileCheck.

## Integration Points
It tests SymbolFileDWARF attribute merging between specification and definition DIEs, including attribute-order independence.

## Risks
A parser that lets `DW_AT_const_value` override a later concrete location would print stale declaration constants. Attribute-order assumptions could make `A::y` fail while `A::x` passes.

## Test and Build Signals
Success is `(const int) A::x = 142` and `(const int) A::y = 242`.
