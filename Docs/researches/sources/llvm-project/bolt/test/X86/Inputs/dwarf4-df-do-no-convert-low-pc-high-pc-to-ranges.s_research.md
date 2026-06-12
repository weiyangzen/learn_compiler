# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-do-no-convert-low-pc-high-pc-to-ranges.s

## Purpose
This split-DWARF v4 fixture verifies that BOLT does not unnecessarily convert simple low-PC/high-PC DIE bounds into range lists. It contains one optimized `main` function, an inlined static helper, a weak optional call target, and several DWO location lists.

## Important APIs/data structures
The executable symbol is `main`, with weak external `_Z13may_not_existv`. The skeleton CU has simple `DW_AT_low_pc` and `DW_AT_high_pc`, not a range attribute. The DWO CU describes abstract inline `helper`, concrete `main`, formal parameters `argc` and `argv`, local variable `j`, an inlined-subroutine DIE for `helper`, and a `DW_TAG_GNU_call_site` for `may_not_exist`. `.debug_addr` indexes `.Lfunc_begin0`, `.Ltmp2`, `.Ltmp1`, `.Ltmp3`, and `.Ltmp4`.

## Control flow
`main` saves `argc`, checks whether `_Z13may_not_existv` is available through the GOT, calls it if present, then performs the inlined helper operation `argc + 1` and returns it. Debug location lists track `argc`, `argv`, and `j` across the optional-call path and epilogue.

## Dependencies
The file depends on split-DWARF GNU forms, weak symbol handling, GOT/PLT relocation support, and BOLT preserving simple contiguous function bounds as low/high PC attributes. It also depends on correct DWO location-list handling for mixed register, constant, and entry-value expressions.

## Integration points
This fixture integrates with BOLT's split-DWARF rewriter around low/high PC policy. The intended behavior is to update address indices and bounds while leaving the CU/subprogram shape as low-PC plus high-PC where a contiguous extent is sufficient.

## Risks
The primary regression risk is over-conversion: if BOLT emits range lists for simple low/high PC DIEs, downstream tests expecting unchanged form semantics fail. A second risk is stale location-list ranges around `.Ltmp1` through `.Ltmp4` after code movement or branch relaxation.

## Test/build signals
A good signal is successful assembly with `llvm-mc -split-dwarf-file=main.dwo -dwarf-version=4`. Post-BOLT dwarfdump should continue to show low-PC/high-PC forms for the relevant DIEs, valid weak-call metadata, and no broken `.debug_loc.dwo` offsets.
