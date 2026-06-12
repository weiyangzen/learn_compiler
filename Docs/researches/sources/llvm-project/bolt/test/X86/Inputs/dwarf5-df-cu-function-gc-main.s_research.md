# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-cu-function-gc-main.s

## Purpose
This fixture is the main translation unit companion for compile-unit/function garbage-collection tests. It encodes `int main() { return 0; }` with DWARF v5 split-DWARF metadata so BOLT can validate behavior when simple CUs are rewritten or preserved.

## Important APIs/Data Structures
The only executable API is `main`. Debug structures include a skeleton `DW_TAG_skeleton_unit` in `.debug_info`, a `.debug_info.dwo` compile unit, abbreviations, string-offset tables, `.debug_addr`, and `.debug_line`. The DWO unit contains a `DW_TAG_subprogram` for `main` and an `int` base type.

## Control Flow
`main` emits a standard frame setup, writes zero to a stack slot, returns zero in `%eax`, restores `%rbp`, and returns. The debug information maps this linear function body to `main.cpp`, with `DW_AT_low_pc` using address index zero and `DW_AT_high_pc` holding the function size.

## Dependencies
The file depends on the x86-64 object format, DWARF v5 split-DWARF sections, and the assembler's support for label arithmetic. It has no external calls or global data dependencies.

## Integration Points
The file pairs with `dwarf5-df-cu-function-gc-helper.s` in tests that link multiple split-DWARF CUs. It provides the always-present `main` root while the helper side can be used to exercise BOLT's handling of other functions and their CUs.

## Risks
The fixture is intentionally small, so any change to `main` length or debug-unit structure can alter the address table and line-table expectations. Since the DWO compile unit references offsets in local string tables, inserting strings or DIE attributes without coordinated offset updates can corrupt the fixture.

## Test/Build Signals
The source comment records the semantic input as `int main() { return 0; }`. Useful signals are successful assembly, a single `main` symbol, a valid `.debug_info` skeleton unit with the expected DWO name `main.dwo`, and BOLT output that does not leave stale CU/function references after rewriting.
