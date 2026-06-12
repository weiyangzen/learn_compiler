# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-locaddrx.s

## Purpose
This file is a split-DWARF v5 assembly input for testing address-indexed location expressions. It comes from `mainlocadddrx.cpp`, defining globals `x` and `y`, a `use(int *, int *)` helper, and `main`.

## Important APIs/Data Structures
Runtime symbols are `_Z3usePiS_`, `main`, global `x`, and global `y`. The primary object contains a `DW_TAG_skeleton_unit`; detailed debug information is in `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_str.dwo`, and `.debug_str_offsets.dwo`. Global variable locations use expression locations containing `DW_OP_addrx`-style address-table indices. `.debug_addr` contains entries for `x`, `y`, `.Lfunc_begin0`, and `.Lfunc_begin1`.

## Control Flow
`use` stores its two pointer arguments on the stack, adds four through the first pointer, subtracts two through the second pointer, and returns. `main` initializes `x` from `argc`, initializes `y` from `argc + 3`, calls `use(&x, &y)`, then returns `x + y`.

## Dependencies
The input depends on DWARF v5 split-unit conventions, a shared DWO ID between skeleton and `.dwo` sections, address tables, GNU pubnames/pubtypes, and x86-64 absolute-address materialization with `movabsq`.

## Integration Points
BOLT must connect skeleton-unit address ranges with DWO DIEs and rewrite address-indexed expressions consistently. The globals and functions in `.debug_addr` are direct integration points for relocation and address remapping.

## Risks
The spelling `mainlocadddrx` and the address-indexed location expressions are easy to confuse with ordinary `DW_FORM_addr` locations. If `.debug_addr` indices are reordered or omitted, variable locations for `x` and `y` become invalid even though the DIEs remain structurally valid.

## Test/Build Signals
Expected build signals include a skeleton CU in `.debug_info`, a compile unit in `.debug_info.dwo`, `.debug_addr` with four entries, and runnable assembly for `main` and `_Z3usePiS_`. A useful test signal is that rewritten DWARF still resolves global variable locations through address indices.
