# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-subprogram-multiple-ranges-other.s

## Purpose
This is the companion "other" object for DWARF5 subprogram multiple-range testing. It mirrors the main-range fixture but uses `_Z12doStuffOtheri` and `_Z9mainOtheriPPKc`, giving the outer BOLT test an additional compile unit with discontinuous subprogram ranges and a separate address table.

## Important APIs/Data Structures
Runtime symbols are `_Z12doStuffOtheri`, its `.__part.1` and `.__part.2` fragments, and `_Z9mainOtheriPPKc`. The debug structures include a DWARF5 compile unit, subprogram DIEs using `DW_AT_ranges`, `.debug_rnglists` with offset entries for the fragmented do-stuff function and the broader CU, `.debug_addr` entries for split fragments and `mainOther`, and string/abbrev/line tables. Formal parameter DIEs describe `val`, `argc`, and `argv`.

## Control Flow
`_Z12doStuffOtheri` has the same discontinuous shape as the main variant: a prologue block, an outlined branch part, an outlined continuation part, and an end marker. `_Z9mainOtheriPPKc` is a normal function with argument handling. The range-list control path maps `DW_RLE_startx_length` entries to indexed starts in `.debug_addr`, allowing debugger consumers to stitch the fragments back into one logical subprogram.

## Dependencies
The fixture depends on ELF section uniqueness, DWARF5 range-list/address-table encodings, C++ mangled symbol names, and x86-64 call/frame conventions. It is meant to be used beside the main multiple-ranges fixture rather than as a broad standalone program.

## Integration Points
The integration target is BOLT's DWARF range-list update path across multiple input objects. This object ensures that debug rewriting is not hard-coded to one function name, one compile-unit name, or one range-list contribution.

## Risks
Manual range-list offsets can become stale if function fragments are renamed or section order changes. Since `.debug_addr` entries are positional, a wrong index can silently point a range to another fragment. Changes to parameter DIEs or string offsets must keep the abbrev and string-offset tables synchronized.

## Test/Build Signals
Validation should show successful assembly, exported C++ symbols for `doStuffOther` and `mainOther`, a DWARF5 `.debug_rnglists` section with multiple `DW_RLE_startx_length` entries, and post-processing dumps where the logical subprogram range includes all intended code fragments.
