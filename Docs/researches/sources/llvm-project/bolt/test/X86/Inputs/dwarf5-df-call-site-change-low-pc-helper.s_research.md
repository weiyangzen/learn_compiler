# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-call-site-change-low-pc-helper.s

## Purpose
This split-DWARF fixture defines `helper(int, int)` plus globals `z` and `d`. It supports tests where BOLT changes code addresses and must keep call-site and low-PC metadata coherent across skeleton and `.dwo` debug information.

## Important APIs/data structures
The exported symbols are `_Z6helperii`, `z`, and `d`. The file includes a DWARF v5 skeleton unit in `.debug_info`, full compile-unit data in `.debug_info.dwo`, `.debug_loclists.dwo` for parameter `z_`, `.debug_abbrev.dwo`, `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_addr`, and GNU pubnames/pubtypes. Address entries cover `z`, `d`, and `.Lfunc_begin0`.

## Control flow
`helper` copies `d_` into `%eax`, adds `z_` into global `z`, adds `d_` into global `d`, stores both globals, multiplies the updated values, and returns the product.

## Dependencies
The file depends on split DWARF conventions, DWO IDs, address-index forms, loclists in `.dwo` sections, and x86-64 calling conventions. It is paired with a main split-DWARF fixture that calls `_Z6helperii`.

## Integration points
BOLT must update or preserve skeleton-unit low/high PC ranges and address-table entries while respecting full-unit data stored in `.dwo` sections. The helper gives a real callee and public-name entries for call-site tests.

## Risks
Split-DWARF metadata creates two places where address semantics matter: the skeleton unit and the DWO unit. Updating one without the other can make call-site or low-PC tests fail. DWO ID mismatches would also break consumer correlation.

## Test/build signals
Good signals include successful assembly/link, BOLT processing split DWARF without losing `.dwo` references, valid public names for `helper`, `z`, and `d`, and address-table entries still resolving after rewriting.
