# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-call-pc-main.s

## Purpose
This fixture models a `main` function that conditionally updates globals and tail-calls `helper(x, y)`. It tests BOLT's DWARF v5 call-site rewrite logic for a normal valid `DW_AT_call_pc` and explicit call-site parameter values.

## Important APIs/data structures
The file defines `main`, global `x`, and global `y`, and references `_Z6helperii`. Its debug information includes `.debug_loclists` entries for `argc` and `argv`, a compile unit with `DW_AT_addr_base` and `DW_AT_loclists_base`, variable DIEs for `x` and `y`, a `main` subprogram DIE marked `DW_AT_call_all_calls`, and a `DW_TAG_call_site` with child `DW_TAG_call_site_parameter` entries. `.debug_addr` maps indexes to `x`, `y`, `.Lfunc_begin0`, and `.Ltmp3`, where `.Ltmp3` is the tail-call location.

## Control flow
`main` compares `argc` against 5. If it is not 5, it returns 0. If it is 5, it stores 5 into `x`, stores 8 into `y`, loads those constants into `%edi` and `%esi`, and tail-jumps to `_Z6helperii`.

## Dependencies
The fixture depends on a linked definition of `_Z6helperii`, DWARF v5 address tables, loclists, and x86-64 register calling conventions. It is paired with `dwarf5-call-pc-helper.s`.

## Integration points
BOLT must update the low PC, high PC, line mappings, address-table entries, location-list ranges, and call-site `DW_AT_call_pc` after code layout changes. The call-site parameter expressions are an integration point for preserving debugger call argument reconstruction.

## Risks
DIE offsets and address indexes are hand-sensitive. Moving `.Ltmp3`, changing tail-call lowering, or replacing the direct jump with a PLT jump can change what BOLT should recognize as the call PC. The fixture is also sensitive to debug section versioning.

## Test/build signals
Good signals are successful assembly/link, BOLT preserving a `DW_TAG_call_site` for `helper`, `DW_AT_call_pc` pointing at the rewritten tail-call address, and parameter values still describing `%esi`/`%edi` call arguments.
