# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-inlined-subroutine-gc-sections-range-helper.s

## Purpose
This helper fixture exercises BOLT handling of inlined-subroutine ranges when code is emitted into separate function sections. It models always-inline functions `doStuff2` and `doStuff2Same` plus `foo(int)`, where `foo` contains inlined copies of both helpers.

## Important APIs/Data Structures
The code symbols are `_Z8doStuff2i`, `_Z12doStuff2Samei`, and `_Z3fooi`, each in its own `.text.*` section. Debug data includes a skeleton unit with `DW_AT_ranges` and `DW_AT_rnglists_base`, `.debug_rnglists`, DWO compile-unit DIEs, abstract subprogram DIEs, concrete subprogram DIEs, and `DW_TAG_inlined_subroutine` entries. GNU pubnames are also present.

## Control Flow
`_Z8doStuff2i` and `_Z12doStuff2Samei` each create a frame, set a local `foo` to three, add it to the argument, and return. `_Z3fooi` computes `doStuff2Same(val) + doStuff2(val)` inline, with separate stack slots and source-line ranges for the two inlined bodies.

## Dependencies
The fixture depends on x86-64 assembly, C++ mangling, function-section emission, DWARF v5 range lists, split-DWARF skeleton/DWO units, and address-table indexes. It has no external runtime calls.

## Integration Points
It pairs with the main fixture for tests involving garbage collection of function sections and preservation of inlined-subroutine ranges. BOLT must keep the CU's range list and inlined-subroutine DIE ranges coherent even when section-level function retention changes.

## Risks
Each function has a distinct `.text.*` section and range-list entry; merging sections or changing symbol order weakens the scenario. Inlined-subroutine DIEs rely on abstract origins and precise low/high PC or range references, so label edits can break expected mapping.

## Test/Build Signals
The source comment records `clang++ -ffunction-sections -g2 -gdwarf-5 -gsplit-dwarf`. Validation signals include three separate text sections, a skeleton CU using `.debug_rnglists`, DWO inlined-subroutine DIEs, and BOLT checks that range lists remain valid after function-section garbage collection.
