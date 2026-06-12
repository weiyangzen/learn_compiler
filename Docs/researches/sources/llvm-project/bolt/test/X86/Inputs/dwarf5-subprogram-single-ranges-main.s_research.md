# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-subprogram-single-ranges-main.s

## Purpose
This file is the non-GC baseline for DWARF5 single-subprogram range-list testing. It defines `_Z7doStuffi` and `main` in ordinary text sections while representing subprogram and compile-unit coverage with `.debug_rnglists` instead of simple low/high PC-only attributes.

## Important APIs/Data Structures
The executable symbols are `_Z7doStuffi` and `main`. Debug data includes a DWARF5 compile unit, subprogram DIEs, formal parameter DIEs, base types, pointer types, `.debug_rnglists` with two entries, `.debug_addr` with indexed function starts, and string/abbrev/line sections. The critical forms are `DW_FORM_rnglistx`, `DW_FORM_addrx`, `DW_FORM_sec_offset`, and indexed string forms.

## Control Flow
The do-stuff routine has a compact branch and epilogue inside one contiguous function. `main` sets up a frame, interacts with the do-stuff routine, and returns. Debug consumers follow the CU's `DW_AT_rnglists_base`, select a range-list entry via `DW_AT_ranges`, then use `.debug_addr` indices to resolve the code coverage for each logical subprogram.

## Dependencies
The fixture depends on x86-64 ELF assembly, DWARF5 range/address bases, and C++ Itanium mangling. It is closely related to the GC variant; together they distinguish normal range rewriting from rewriting when code may be eliminated.

## Integration Points
This input integrates with BOLT's DWARF5 range-list rewriting path for ordinary functions. It provides a focused regression target for preserving range-list encodings even when the machine code is not split into multiple unique sections.

## Risks
The file can produce a superficially valid object even if range-list indexes refer to the wrong address entries, so textual assembly success is not enough. The hand-maintained `.debug_rnglists` offset table, `.debug_addr` order, and DIE operands must be changed together. Accidentally converting the test to low/high PC would remove the behavior under test.

## Test/Build Signals
Expected signals are successful assembly, exported `_Z7doStuffi` and `main`, and DWARF dumps showing range-list-based coverage for the CU/subprograms. Post-BOLT validation should show updated address/range entries without invalid `DW_FORM_rnglistx` references.
