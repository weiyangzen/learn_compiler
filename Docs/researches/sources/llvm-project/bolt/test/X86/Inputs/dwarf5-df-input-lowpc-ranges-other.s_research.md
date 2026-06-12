# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-input-lowpc-ranges-other.s

## Purpose

This file is the companion DWARF v5 split-DWARF fixture for `mainOther.cpp` in the low-PC plus ranges tests. It provides a second CU with the same structural problem as the `main.cpp` fixture but with different symbol names, source locations, and range lengths, allowing BOLT tests to validate multi-CU range rewriting and batching.

## Important APIs/Data Structures

- Text symbols `_Z12doStuffOtheri`, `_Z13doStuffOther2i`, and `_Z9mainOtheriPPKc` model the second translation unit.
- Unique text sections for `_Z12doStuffOtheri.__part.1`, `_Z12doStuffOtheri.__part.2`, `_Z9mainOtheriPPKc.__part.1`, and `_Z9mainOtheriPPKc.__part.2` create fragmented function bodies.
- `.debug_info` contains a DWARF v5 skeleton unit with `DW_AT_low_pc`, `DW_AT_ranges`, `DW_AT_addr_base`, and `DW_AT_rnglists_base`.
- `.debug_info.dwo` contains concrete and abstract subprogram DIEs, variable and parameter DIEs, and inlined-subroutine DIEs for the two helper calls.
- `.debug_rnglists` and `.debug_rnglists.dwo` encode both CU-level and DWO-level ranges using `DW_RLE_startx_length`, `DW_RLE_base_addressx`, and `DW_RLE_offset_pair`.

## Control Flow

`doStuffOther` conditionally increments its input, with the branch target and return path split into basic-block sections. `doStuffOther2` computes `val + 3`. `_Z9mainOtheriPPKc` inlines both helpers: it conditionally executes the first inline increment, then computes the second inline result, adds them, and returns.

The debug sections mirror this flow with separate ranges for out-of-line helpers, the inlined helper bodies inside `mainOther`, and the surrounding function. BOLT must rewrite those ranges independently from the `main.cpp` CU even when both objects are linked into the same executable.

## Dependencies

The fixture depends on LLVM MC, x86-64 ELF, split-DWARF `.dwo` section conventions, DWARF v5 range lists, and function/basic-block section layout. It is assembled with `-split-dwarf-file=mainOther.dwo` in the relevant lit tests.

## Integration Points

This file is consumed with `dwarf5-df-input-lowpc-ranges-main.s` by `dwarf5-df-input-lowpc-ranges-cus.test` and `dwarf5-df-larger-batch-size.test`. It exercises BOLT's multi-CU debug pipeline, including per-CU address-table bases, range-list bases, DWO output naming, parallel debug processing, and CU batch-size behavior.

## Risks

Because it intentionally duplicates the main fixture pattern, regressions can be hidden if both CUs accidentally share state in BOLT's debug updater. Risks include reused address/range bases across CUs, incorrect `DW_AT_dwo_name` remapping for `mainOther.dwo.dwo`, and range lengths that are updated using the wrong CU's code layout.

## Test/Build Signals

Expected test output includes a second skeleton unit whose `DW_AT_dwo_name` is `mainOther.dwo.dwo`, whose `DW_AT_ranges` list has its own base offsets, and whose address list is separate from the first CU. DWO dumps should show the `mainOther` subprogram and inline ranges updated consistently with the second object's basic-block section lengths.
