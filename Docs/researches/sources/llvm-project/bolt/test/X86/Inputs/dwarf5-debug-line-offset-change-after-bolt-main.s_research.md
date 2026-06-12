# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-line-offset-change-after-bolt-main.s

## Purpose
This fixture exercises BOLT behavior when `.debug_line` offsets can change after rewriting. It contains two function sections, `foo(int)` and `main`, compiled with DWARF v5, function sections, ranges, and a CU whose address coverage is represented by range lists.

## Important APIs/data structures
The exported symbols are `_Z3fooi` and `main`. Debug structures include a compile unit using `DW_AT_ranges`, `DW_AT_rnglists_base`, `DW_AT_addr_base`, and `DW_AT_stmt_list`; subprogram DIEs for `foo` and `main`; formal parameters and local variables; pointer and base types; `.debug_addr`; `.debug_rnglists`; and `.debug_line`.

## Control flow
`foo` branches on whether its parameter equals 1, returning 2 for that case and 1 otherwise. `main` copies `argc` into a local `j`, conditionally calls `foo(argc)` when `j == 3`, adds the result into `j`, and returns `j`.

## Dependencies
The fixture depends on x86-64 frame and call conventions, function-section emission, DWARF v5 range lists, address tables, and line-table references. It has no external runtime callee because `foo` is defined in the same file.

## Integration points
BOLT may reorder or rewrite the two functions, changing offsets in generated or copied debug sections. The critical integration point is updating `DW_AT_stmt_list` and any related line-table references consistently when `.debug_line` content moves.

## Risks
Range-list and address-table indexes are tightly coupled to the function labels. Incorrect range rewriting can detach the CU from one function. Incorrect line offset rewriting can make decoded line rows point into another line table or stale bytes.

## Test/build signals
Good signals include successful assembly, BOLT emitting valid ranges for both `_Z3fooi` and `main`, and DWARF dumps after BOLT showing `DW_AT_stmt_list` points at the correct shifted `.debug_line` contribution.
