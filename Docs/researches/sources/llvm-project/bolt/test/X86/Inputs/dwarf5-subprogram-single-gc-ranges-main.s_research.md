# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-subprogram-single-gc-ranges-main.s

## Purpose
This fixture tests DWARF5 range-list handling for a single-section subprogram in a garbage-collection-oriented scenario. It defines `_Z7doStuffi` and `main` with DWARF5 `DW_AT_ranges` metadata, but unlike the multiple-range fixture the code is not split into unique outlined sections.

## Important APIs/Data Structures
The main code symbols are `_Z7doStuffi` and `main`. Debug structures include `.debug_info` with compile-unit and subprogram DIEs, `.debug_rnglists` containing two range-list entries, `.debug_addr` with indexed starts for both functions, `.debug_str_offsets`, `.debug_str`, `.debug_abbrev`, and `.debug_line`. The range lists use `DW_RLE_startx_length`, and the DIEs use `DW_FORM_rnglistx` plus address/range base attributes.

## Control Flow
`_Z7doStuffi` has a normal conditional-flow shape inside one function body, with temporary labels around the branch and epilogue. `main` is a compact caller/return function. Debug control flow maps a subprogram's range-list index to address-table entries and lengths, allowing the test to distinguish live ranges that should survive from ranges that may be affected by section garbage collection.

## Dependencies
The file depends on DWARF5 range-list semantics, x86-64 ELF assembly, C++ mangled symbol conventions, and linker/BOLT behavior around keeping or discarding code ranges. The "gc" naming indicates interaction with tests that exercise removal of unused sections or code while preserving correct debug ranges.

## Integration Points
The BOLT integration point is the range-list updater for functions whose code remains contiguous but whose debug representation still uses `.debug_rnglists`. This catches implementations that only update low/high PC pairs or only handle fragmented range lists.

## Risks
If a function is removed or folded by a test configuration, range-list entries may point to discarded code unless BOLT updates or drops them correctly. The debug address table and range list are positional and must remain synchronized. Small edits to labels defining `.Ltmp*` and `.Lfunc_end*` can change lengths used in range encoding.

## Test/Build Signals
A valid fixture assembles with `_Z7doStuffi`, `main`, `.debug_rnglists`, and `.debug_addr`. Strong validation is a DWARF dump after the outer test's GC/BOLT step showing no range entries to removed code and no malformed range-list index diagnostics.
