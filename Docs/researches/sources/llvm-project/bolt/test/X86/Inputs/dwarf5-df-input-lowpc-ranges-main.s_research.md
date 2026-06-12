# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-input-lowpc-ranges-main.s

## Purpose

This assembly file is a DWARF v5 split-DWARF BOLT test input for a skeleton CU that starts with both `DW_AT_low_pc` and `DW_AT_ranges`. It models a `main.cpp` translation unit compiled with `-fbasic-block-sections=all`, `-ffunction-sections`, `-gdwarf-5`, and split DWARF, so BOLT must rewrite fragmented function ranges and their DWO references.

## Important APIs/Data Structures

- Text symbols `_Z7doStuffi`, `_Z8doStuff2i`, and `main` provide the concrete code under test.
- Basic-block sections such as `_Z7doStuffi.__part.1`, `_Z7doStuffi.__part.2`, `main.__part.1`, and `main.__part.2` create non-contiguous address ranges.
- `.debug_info` contains a `DW_TAG_skeleton_unit` with `DW_AT_low_pc`, `DW_AT_ranges`, `DW_AT_addr_base`, and `DW_AT_rnglists_base`.
- `.debug_rnglists` contains the skeleton CU's `DW_RLE_startx_length` entries covering the fragmented text layout.
- `.debug_info.dwo` contains DWO-side `DW_TAG_subprogram`, `DW_TAG_inlined_subroutine`, parameter, variable, pointer, and base-type DIEs.
- `.debug_rnglists.dwo` contains multiple range lists for the DWO subprograms and inline instances.

## Control Flow

The first helper, `doStuff`, branches between an increment block and a return block split into unique text sections. `doStuff2` is linear: it stores the argument, initializes `foo` to `3`, adds it to the argument, and returns. `main` is also split: it inlines `doStuff`, jumps across basic-block sections, then inlines `doStuff2`, adds both results, and returns.

Debug control flow follows the fragmented code. The skeleton unit range list covers all emitted code sections for the CU, while the DWO compile unit assigns range-list indices to concrete subprograms and inlined subroutines. BOLT is expected to update address tables and convert or preserve range-list references after layout changes.

## Dependencies

This input depends on x86-64 ELF assembly, DWARF v5 range-list encoding, split-DWARF `.dwo` sections, and LLVM's MC syntax for unique basic-block sections. It is linked and rewritten by tests using `llvm-mc`, Clang, `llvm-bolt --update-debug-sections`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

The file is used by `dwarf5-df-input-lowpc-ranges.test`, `dwarf5-df-input-lowpc-ranges-cus.test`, `dwarf5-df-larger-batch-size.test`, and `dwarf5-override-comp-dir.test`. It is the primary `main` CU in single-CU and multi-CU tests that validate BOLT range-list updates, DWO name handling, and CU batching behavior.

## Risks

The fixture is sensitive to address-table index ordering because the expected output reasons about exact range starts and lengths. The presence of both `DW_AT_low_pc` and `DW_AT_ranges` can expose bugs where BOLT incorrectly keeps stale low-PC data or fails to rebuild range lists. Basic-block sections increase the chance of range fragmentation mistakes.

## Test/Build Signals

Healthy test output shows `llvm-dwarfdump --debug-rnglists`, `--debug-addr`, and `--debug-info` reporting a skeleton unit with `DW_AT_dwo_name` rewritten to `main.dwo.dwo`, `DW_AT_low_pc` set to zero, a valid `DW_AT_ranges` list, and updated DWO subprogram ranges. Multi-CU tests additionally confirm this CU can be processed alongside `mainOther.cpp` with parallel CU processing and different batch sizes.
