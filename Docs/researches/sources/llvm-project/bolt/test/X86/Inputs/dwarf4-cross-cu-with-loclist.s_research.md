# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-cross-cu-with-loclist.s

## Purpose
This file is a hand-preserved DWARF v4 assembly fixture for a BOLT cross-CU location-list test. It models two linked C++ translation units, `main.cpp` and `helper1.cpp`, where optimized code and debug information describe `main`, `_Z4foo2i`, two structure types (`Foo`, `Foo2`), inlined helper functions, and variable location lists.

## Important APIs/data structures
The executable surface is two X86-64 functions: `main`, returning `2 * argc + 6`, and `_Z4foo2i`, returning `i + 3`. The debug data is the real test surface: two `DW_TAG_compile_unit` records, a shared `.debug_abbrev`, `.debug_info` references using both `DW_FORM_ref_addr` and `DW_FORM_ref4`, `.debug_loc` entries `.Ldebug_loc0` and `.Ldebug_loc1`, and a shared `.debug_line` table anchor `.Lline_table_start0`. The location lists use piece expressions for split aggregate state: register `%rdi` plus literal `3` as `DW_OP_piece` fragments.

## Control flow
`main` has a single straight-line block with a `leal` and `retq`. `_Z4foo2i` is similarly straight-line, with line labels around the return for inlined-subroutine bounds. The debug control flow is more complex: CU 0 owns `main` and `Foo`; CU 1 owns the abstract helper, `Foo2`, concrete `_Z4foo2i`, and an inlined-subroutine DIE whose range is `.Lfunc_begin1` to `.Ltmp1`.

## Dependencies
The file depends on LLVM's integrated assembler accepting DWARF v4 directives, GNU-style debug extensions, `.debug_loc`, `.debug_abbrev`, `.debug_info`, `.debug_str`, and `.debug_line` sections. It also assumes BOLT can parse cross-CU references emitted as absolute `.debug_info+offset` references and relative CU-local offsets.

## Integration points
The companion BOLT test assembles this input with `llvm-mc`, links it, runs BOLT, and checks that cross-CU references and DWARF v4 location lists survive conversion or rewriting. The important integration point is BOLT's debug-info rewriter, especially address/range rewriting, `DW_AT_stmt_list` preservation, and handling of a variable location list referenced by `DW_FORM_sec_offset`.

## Risks
The main risk is accidental offset drift: many DIE references are hard-coded numeric offsets or `.debug_info+N` expressions. Any edit to abbrev order, DIE size, or string/reference forms can silently invalidate the fixture. Another risk is that both CUs point at the same line-table label, so changes to line-table generation or BOLT line-table splitting can affect multiple DIEs at once.

## Test/build signals
Expected build signal is successful assembly as DWARF v4 X86-64 with `llvm-mc -dwarf-version=4 -filetype=obj -triple x86_64-unknown-linux`. Useful validation signals are `llvm-dwarfdump --debug-info --debug-loc` showing two CUs, two valid location lists, valid cross-CU type/member references, and no malformed DIE-offset diagnostics after BOLT processing.
