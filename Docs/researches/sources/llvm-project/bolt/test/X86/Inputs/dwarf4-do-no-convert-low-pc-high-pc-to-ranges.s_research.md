# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-do-no-convert-low-pc-high-pc-to-ranges.s

## Purpose

This non-split DWARF4 assembly fixture verifies that BOLT does not unnecessarily convert direct `DW_AT_low_pc` plus `DW_AT_high_pc` address descriptions into range-list form. The source model has a weak `may_not_exist` call, an inlined static `helper`, and optimized variable locations.

## Important APIs/Data Structures

The only emitted function body is `main`; `_Z13may_not_existv` is a weak external reference. Key debug structures are `.debug_loc` entries for `argc`, `argv`, and `j`, `.debug_abbrev` definitions for compile unit, subprogram, inlined subroutine, call site, formal parameter, and variable DIEs, and `.debug_info` DIEs using direct `DW_AT_low_pc` and `DW_AT_high_pc` forms.

## Control Flow

`main` saves `argc` in `%ebx`, checks the GOT entry for the weak function, conditionally calls it, increments the saved value as the inlined `helper`, returns the incremented value, and records changing variable locations across the branch and epilogue. The inlined `helper` DIE covers the `.Ltmp2` to `.Ltmp3` span directly.

## Dependencies

The fixture depends on optimized X86-64 code generation, weak symbol relocation syntax, `.debug_loc` location lists, GNU entry-value expressions, and standard DWARF4 low/high PC attributes. It does not use split-DWARF sections.

## Integration Points

BOLT consumes this object when checking preservation of compact contiguous address ranges. It must update direct low/high PC attributes after layout changes while retaining the attribute form, and it must keep location-list ranges aligned with the rewritten code addresses.

## Risks

Converting all low/high PC pairs to `.debug_ranges` can change expected debugger output and expand debug info unnecessarily. Another risk is treating weak call-site metadata as a real emitted function body and creating spurious range entries.

## Test/Build Signals

After assembly or BOLT rewriting, debug dumps should still show compile-unit, subprogram, inlined-subroutine, and GNU call-site DIEs described by low/high PC attributes rather than new range-list attributes. The `.debug_loc` lists should remain terminated and tied to offsets from `.Lfunc_begin0`.
