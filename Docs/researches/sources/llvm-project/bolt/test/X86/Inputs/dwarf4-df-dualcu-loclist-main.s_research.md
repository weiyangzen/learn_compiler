# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-dualcu-loclist-main.s

## Purpose
This is the optimized main side of the dual-CU split-DWARF location-list test. It defines `use`, `main`, globals `x` and `y`, and debug metadata for an inlined `use` plus a tail call to external `helper`.

## Important APIs/data structures
The executable symbols are `_Z3usePiS_`, `main`, `x`, and `y`, with `main` tail-calling `_Z6helperii`. The DWO CU describes globals, an abstract inline `use`, concrete `use`, concrete `main`, declaration-only `helper`, pointer/base types, and a `DW_TAG_GNU_call_site`. `.debug_loc.dwo` entries track `argc` and `argv`, and `.debug_addr` indexes globals, function starts, tail-call site `.Ltmp5`, and temporary labels `.Ltmp4` and `.Ltmp2`.

## Control flow
`use` directly increments `*x` and decrements `*y`. `main` folds the inlined `use` effects into straight-line optimized code: it stores `argc + 4` to `x`, stores `argc + 1` to `y`, moves the helper arguments into `%edi`/`%esi`, and tail-calls `_Z6helperii`.

## Dependencies
The file depends on the helper loclist fixture providing `_Z6helperii`, split-DWARF v4 GNU forms, `.debug_loc.dwo`, and address-index low-PC attributes. It also depends on BOLT preserving inlined-subroutine metadata even though the optimized machine code has no explicit call to `use`.

## Integration points
This main file and the helper loclist file together test multi-CU split-DWARF rewriting with location lists in both CUs. Important integration points are the inlined-subroutine DIE for `use`, the tail-call DIE for `helper`, and location lists whose ranges are tied to labels inside `main`.

## Risks
Address-table indices serve several roles, so accidental reordering can break globals, function low PCs, call-site low PC, or location-list ranges. Since `main` tail-calls the helper, BOLT must preserve call-site metadata at a non-returning branch while also updating any relocated `.Ltmp5` address.

## Test/build signals
Expected signals are successful assembly/link with the helper fixture and dwarfdump output showing two split-DWARF CUs, valid location lists for `argc` and `argv`, an inlined `use` DIE in `main`, and a tail-call site resolving to the helper declaration after BOLT.
