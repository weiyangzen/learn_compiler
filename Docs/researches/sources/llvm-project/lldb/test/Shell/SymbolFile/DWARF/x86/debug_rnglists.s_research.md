# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_rnglists.s

## Purpose
This test validates DWARF v5 `.debug_rnglists` decoding for lexical blocks in ordinary, non-split debug info. It covers two compile units/functions with different range-list bases.

## Important APIs/Data Structures
The file defines functions `rnglists` and `rnglists2`, `.debug_abbrev`, `.debug_info`, and `.debug_rnglists`. Important attributes include `DW_AT_rnglists_base` and `DW_FORM_rnglistx`; entries include `DW_RLE_offset_pair` and `DW_RLE_end_of_list`.

## Control Flow
`llvm-mc` assembles the object. LLDB performs symbol lookups for `lookup_rnglists` and `lookup_rnglists2`; each lookup must expand the correct range-list table relative to that CU's base.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and DWARF v5 range-list semantics.

## Integration Points
This integrates CU-local rnglists bases, function lookup, lexical block DIE parsing, and range formatting.

## Risks
Risks include sharing a range-list base across compile units, interpreting `DW_FORM_rnglistx` as a raw offset, or dropping discontinuous ranges.

## Test and Build Signals
Passing signals include a first child range set `[0x1-0x2)[0x3-0x4)` and a second child range `[0x5-0x7)`.
