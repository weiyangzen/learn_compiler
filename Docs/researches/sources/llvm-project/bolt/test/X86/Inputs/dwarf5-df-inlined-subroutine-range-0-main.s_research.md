# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-inlined-subroutine-range-0-main.s

## Purpose

This assembly file is a DWARF v5 split-DWARF BOLT regression fixture for an edge case where a `DW_TAG_inlined_subroutine` carries `DW_AT_ranges` with index `0`. The header comment notes it was manually modified to set one inline range to zero, so its main purpose is to ensure BOLT does not misinterpret the zero range index as absent data while updating split debug sections.

## Important APIs/Data Structures

- Text symbols `_Z7doStuffi`, `_Z11doStuffSamei`, and `main` model two always-inlined C++ helper functions and a caller containing their inlined bodies.
- `.debug_info` contains a DWARF v5 `DW_TAG_skeleton_unit` with `DW_AT_low_pc`, `DW_AT_ranges`, `DW_AT_addr_base`, and `DW_AT_rnglists_base`.
- `.debug_info.dwo` contains the full compile unit with concrete `DW_TAG_subprogram` DIEs, abstract inline origins, and two `DW_TAG_inlined_subroutine` DIEs.
- `.debug_rnglists` and `.debug_rnglists.dwo` are the key data structures: the skeleton unit range list uses `DW_RLE_startx_length`, while the DWO range lists use `DW_RLE_base_addressx` plus `DW_RLE_offset_pair`.
- `.debug_addr`, `.debug_str_offsets`, `.debug_str_offsets.dwo`, `.debug_str.dwo`, and `.debug_line` provide the address, string, and source-line indices consumed by the DIE forms.

## Control Flow

The executable code first defines standalone out-of-line bodies for `doStuff` and `doStuffSame`, each loading its integer argument, conditionally incrementing it, and returning it. `main` stores `argc`, executes the two helper bodies inline, spills the result of the first inline expansion, computes the second, adds both values, and returns.

The debug flow is the relevant behavior: the skeleton CU references a range-list index, and the DWO compile unit maps subprograms and inline instances back to address indices and range-list entries. One inlined subroutine references `DW_AT_ranges` index `0`; BOLT must preserve that as a valid range-list reference and convert it into updated low/high PC output rather than dropping it as a null-like value.

## Dependencies

The fixture depends on LLVM MC accepting DWARF v5 split-DWARF directives and address/range forms for x86-64 ELF. The associated lit test assembles it with `llvm-mc`, links it with Clang using split DWARF, runs `llvm-bolt --update-debug-sections`, and inspects output with `llvm-dwarfdump` and `FileCheck`.

## Integration Points

This input is consumed by `bolt/test/X86/dwarf5-df-inlined-subroutine-range-0.test`. It integrates with BOLT debug-info rewriting for split DWARF, especially range-list parsing, address-table updates, inline subroutine materialization, and conversion of DWO-side range references after code layout changes.

## Risks

The main risk is semantic ambiguity around numeric zero: a parser or rewriter could treat `DW_AT_ranges = 0` as missing, even though this file intends it as range-list index zero. The fixture is also sensitive to exact DIE offsets, address-index ordering, and range-list bases; small manual edits to section sizes or abbreviation layouts can invalidate the test expectations.

## Test/Build Signals

The test signal is successful assembly, link, BOLT rewrite, and `llvm-dwarfdump` output showing `DW_TAG_inlined_subroutine` entries with `DW_AT_abstract_origin`, call-site attributes, and updated `DW_AT_low_pc`/`DW_AT_high_pc` forms. A failure usually appears as missing inline DIE attributes, unresolved or malformed address indices, or BOLT mishandling the zero range-list index.
