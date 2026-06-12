# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-line-not-modified-main.s

## Purpose
This file is the main-function counterpart for DWARF v5 debug-line preservation tests. It models `int main() { return 0; }` under `/test/main.cpp` and gives BOLT a simple function CU whose line table should remain stable in the targeted scenario.

## Important APIs/data structures
The exported function is `main`. The debug data contains a compile unit, `DW_TAG_subprogram` for `main`, an `int` base type, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`. The line program is anchored through `DW_AT_stmt_list` pointing to `.Lline_table_start0`.

## Control flow
`main` uses a standard frame setup, stores zero to a local stack slot, returns zero, and exits through the epilogue. `.loc` marks the function start and return statement.

## Dependencies
There are no external symbols. The file depends on normal x86-64 unwind directives and DWARF v5 section support.

## Integration points
BOLT integrates with this file through function discovery and line-table preservation. It should recognize `main` but not produce unrelated `.debug_line` churn when the test expects unchanged line metadata.

## Risks
The fixture is intentionally small, so any compiler or assembler change can produce visible line-table differences. If BOLT decides to split or reorder `main`, the unchanged-line expectation may no longer apply.

## Test/build signals
Signals include successful assembly, a valid `main` range in `.debug_info`, BOLT completion, and decoded `.debug_line` rows still corresponding to `/test/main.cpp` lines 1 and 2 without unexpected offsets or file-table changes.
