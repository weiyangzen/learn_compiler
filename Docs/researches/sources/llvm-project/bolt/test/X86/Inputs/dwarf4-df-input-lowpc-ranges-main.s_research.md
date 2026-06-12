# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-input-lowpc-ranges-main.s

## Purpose

This assembly fixture represents the main translation unit for a DWARF4 split-DWARF BOLT test built with `-fbasic-block-sections=all`, `-ffunction-sections`, `-g2`, `-gdwarf-4`, and `-gsplit-dwarf`. It stresses the combination of skeleton CU `DW_AT_low_pc` zero, explicit `DW_AT_GNU_ranges_base`, and function/inlined-subroutine ranges that span fragmented basic-block sections.

## Important APIs/Data Structures

The code symbols are `_Z7doStuffi`, `_Z8doStuff2i`, and `main`. Fragmented block entry points include `_Z7doStuffi.__part.1`, `_Z7doStuffi.__part.2`, `main.__part.1`, and `main.__part.2`. Important debug structures are `.debug_ranges` lists `.Ldebug_ranges0` through `.Ldebug_ranges3`, the skeleton `.debug_info` CU with `DW_AT_GNU_ranges_base`, DWO subprogram DIEs using `DW_AT_ranges`, and DWO inlined-subroutine DIEs combining ranges and low/high PC forms.

## Control Flow

`doStuff` conditionally increments its argument and is split into entry, then, and exit sections. `doStuff2` adds a local constant `foo = 3`. `main` inlines both helpers, so its control flow also has a basic-block-section split around the conditional increment and then a straight-line addition of the second helper result.

## Dependencies

The file depends on X86-64 System V calling conventions, assembler support for `unique` section groups, CFI directives, DWARF4 range lists, split-DWARF `.dwo` sections, and GNU extension forms for range base, address base, and indexed strings.

## Integration Points

This is paired conceptually with the "other" translation-unit fixture in the same test family. BOLT reads the fragmented text layout, rewrites addresses after optimization, and must update all ranges relative to the `.debug_ranges` base while leaving split-DWARF references coherent through `.debug_addr` and the DWO ID.

## Risks

The primary risk is incorrectly normalizing low/high PC or range-list entries when a function is split across multiple sections. If BOLT loses `DW_AT_GNU_ranges_base`, miscomputes range offsets, or assumes all function code is contiguous, inlined frames and CU coverage can become wrong.

## Test/Build Signals

Assembly should create an object with separate basic-block sections and `.debug_ranges` entries covering `doStuff`, `doStuff2`, and `main`. A useful debug dump signal is that the skeleton CU retains low PC zero plus `DW_AT_ranges`, while DWO subprograms and inlined-subroutine entries still resolve to their intended range lists.
