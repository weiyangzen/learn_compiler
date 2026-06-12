# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-empty-arange-helper.s

## Purpose
This helper input models a DWARF v5 compile unit with multiple functions and a global variable while using CU-level range-list coverage. Its name indicates a test around empty or absent address-range table behavior: the important data is in `.debug_rnglists` and `.debug_addr`, not an explicit populated `.debug_aranges` section.

## Important APIs/Data Structures
The exported functions are `_Z6helperv`, `_Z12helperhelperv`, and `_Z13helperhelper2v`; the exported data symbol is `Foo`. Debug sections include `.debug_abbrev`, `.debug_info` version 5, `.debug_rnglists`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`. Abbreviations cover compile unit, variable, base type, and subprogram DIEs with `DW_FORM_addrx`, `DW_FORM_rnglistx`, `DW_FORM_ref4`, and `DW_AT_rnglists_base`.

## Control Flow
Each helper function is a small leaf routine with line records and a simple return path. The CU debug entry has `DW_AT_low_pc` set to zero and `DW_AT_ranges` indexing the range list, which in turn enumerates the function ranges through address indexes and offset pairs.

## Dependencies
The file depends on x86-64 ELF assembly, DWARF v5 range-list and address-table semantics, and local labels for each helper function. It is paired conceptually with `dwarf5-empty-arange-main.s`, which supplies the main CU for the same reproducer directory.

## Integration Points
The key integration point is address range discovery by tools. BOLT must use `.debug_rnglists`/`.debug_addr` accurately even if `.debug_aranges` is empty or not emitted. The global `Foo` and three helper functions provide distinct symbol kinds to keep code and data DIE handling separate.

## Risks
Risks include assuming `.debug_aranges` is authoritative, dropping a range-list entry for one helper function, corrupting indexed addresses during layout changes, or incorrectly assigning the global variable to a code range. The CU low PC of zero is a sensitive sentinel paired with explicit ranges.

## Test/Build Signals
The input has no embedded `RUN` or `CHECK` lines. Signals are successful assembly, exported helper symbols and `Foo`, `.debug_info` version 5, a valid `.debug_rnglists` table, and post-rewrite debug dumps where all three helper functions remain covered by the CU ranges.
