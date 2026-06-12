# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-debug-line-offset-change-after-bolt-main.s

## Purpose
This file is the main object for a BOLT regression test where debug-line section layout changes after optimization. It provides two function sections, `_Z3fooi` and `main`, with a CU range list spanning both functions.

## Important APIs/data structures
The executable functions are `_Z3fooi(int)` and `main(int,char**)`. Debug structures include a compile unit with `DW_AT_ranges`, subprogram DIEs for both functions, formal parameters, a local variable `j`, pointer/base types, and `.debug_ranges` entries for the two function extents. The CU's `DW_AT_stmt_list` points at `.Lline_table_start0`.

## Control flow
`_Z3fooi` branches on whether `i == 1`, returning `2` or `1`. `main` saves `argc` and `argv`, initializes `j`, conditionally calls `_Z3fooi` when `j == 3`, updates `j`, and returns it. The `.loc` records deliberately span multiple basic blocks and function sections.

## Dependencies
The file depends on function-section assembly, DWARF v4 range lists, and BOLT's ability to rewrite ranges, function addresses, and line-table offsets together. It is paired with the helper type-unit fixture for multi-object debug-line offset coverage.

## Integration points
The companion test assembles this file, links it with the helper, runs BOLT, and checks that `DW_AT_stmt_list` offsets remain valid after BOLT changes `.debug_line`. This file provides normal compile-unit line-table references and function range rewriting, complementing the helper's type-unit references.

## Risks
The fixture is sensitive to edits in `.debug_ranges`, `.debug_info` lengths, and line-table anchors. Reordering functions or changing labels without updating range entries can cause consumers to attribute line rows to the wrong function. BOLT-specific risk is converting or rewriting ranges while losing the original line-table association.

## Test/build signals
Clean `llvm-mc -dwarf-version=4 -filetype=obj -triple x86_64-unknown-linux` assembly is the first signal. Post-processing should show a valid CU range list covering `_Z3fooi` and `main`, valid subprogram bounds, and no broken `DW_AT_stmt_list` offsets in `llvm-dwarfdump` after BOLT.
