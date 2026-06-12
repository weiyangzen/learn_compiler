# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-no-base.s

## Purpose

This fixture tests a split-DWARF skeleton that uses a CU low PC of zero and a `DW_AT_ranges` list but has no explicit `DW_AT_GNU_ranges_base` in the skeleton abbreviation. It represents a minimal two-function program, `foo` and `main`, generated from `clang++ -ffunction-sections -g2 -gdwarf-4 -gsplit-dwarf -S main.cpp`.

## Important APIs/Data Structures

The executable symbols are `_Z3foov` and `main`. The relevant DWARF structures are the skeleton `.debug_info` compile unit, `.debug_ranges0` covering both functions, split `.debug_info.dwo` subprogram DIEs with `DW_FORM_GNU_addr_index` low-PC entries, `.debug_addr` containing function begin labels, and GNU pubnames/pubtypes for `foo`, `main`, and `int`.

## Control Flow

`foo` is a trivial function returning zero. `main` creates a small frame, calls `_Z3foov`, and returns the call result. The range list in `.debug_ranges0` includes the full address span of both function sections.

## Dependencies

The file depends on X86-64 assembler support, function sections, DWARF4 split-DWARF extension forms, `.debug_ranges`, `.debug_addr`, and GNU public-name/type sections. The DWO section references address-table indexes rather than direct executable addresses.

## Integration Points

BOLT DWARF rewriting must infer the correct base semantics when a ranges attribute is present without a GNU ranges-base attribute. The `.debug_addr` table still provides address resolution for DWO low-PC indexes, so BOLT has to coordinate skeleton range rewriting with DWO address-table preservation.

## Risks

The risk under test is assuming that every range-list-using split-DWARF skeleton has an explicit base. If the rewriter treats the missing base as an error, or applies a wrong base when updating ranges, the CU coverage for `foo` and `main` will be corrupted.

## Test/Build Signals

Successful assembly should yield two function sections and a `.debug_ranges` list with two non-empty pairs followed by a zero terminator. A debug dump should show a skeleton CU with `DW_AT_low_pc` zero, `DW_AT_ranges`, and no `DW_AT_GNU_ranges_base` attribute.
