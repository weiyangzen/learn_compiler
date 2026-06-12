# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-input-lowpc-ranges-other.s

## Purpose

This file is the companion "other" translation-unit fixture for the DWARF4 split-DWARF, low-PC-plus-ranges scenario. It mirrors the main fixture with differently named C++ entities from `mainOther.cpp`, giving tests a second CU with its own DWO ID, strings, range lists, and basic-block-section fragments.

## Important APIs/Data Structures

The exported symbols are `_Z12doStuffOtheri`, `_Z13doStuffOther2i`, and `_Z9mainOtheriPPKc`. Split basic-block labels include `_Z12doStuffOtheri.__part.1`, `_Z12doStuffOtheri.__part.2`, `_Z9mainOtheriPPKc.__part.1`, and `_Z9mainOtheriPPKc.__part.2`. The core data structures are the skeleton compile unit, `.debug_ranges` entries `.Ldebug_ranges0` through `.Ldebug_ranges3`, `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_addr`, and GNU pubnames/pubtypes.

## Control Flow

`doStuffOther` conditionally increments the argument and is split across unique text sections. `doStuffOther2` adds local constant `foo = 3`. `mainOther` inlines both helpers and returns the sum, with the first inline body split into multiple basic-block sections and the second inline body emitted as straight-line code.

## Dependencies

The fixture depends on GNU assembler syntax, X86-64 code generation, `.section ...,unique,N` support, DWARF4 split-DWARF sections, `.debug_ranges`, `DW_AT_GNU_ranges_base`, `DW_AT_GNU_addr_base`, `DW_AT_GNU_dwo_name`, and `DW_AT_GNU_dwo_id`.

## Integration Points

In a multi-CU BOLT test, this file verifies that range and address-base rewriting is not accidentally globalized across CUs. Its DWO ID and DWO filename differ from the main fixture, so consumers must match the correct skeleton to the correct DWO payload.

## Risks

Because this file intentionally duplicates the pattern of the main fixture, copy/paste changes can silently desynchronize symbol names, range-list offsets, or string indexes. BOLT bugs may only appear when multiple CUs share the same structural pattern but have independent range bases.

## Test/Build Signals

The object should expose three C++ symbols and several unique text fragments. Debug inspection should show a skeleton CU with low PC zero, a ranges base, a CU range list covering all emitted code for this TU, and DWO DIEs whose ranges resolve to the `mainOther.cpp` labels.
