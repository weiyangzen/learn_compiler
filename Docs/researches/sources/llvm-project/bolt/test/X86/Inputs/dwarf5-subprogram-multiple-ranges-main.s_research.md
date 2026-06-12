# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-subprogram-multiple-ranges-main.s

## Purpose
This fixture tests DWARF5 `DW_AT_ranges` handling for a subprogram whose machine code is split across multiple text sections. It is the main-object variant: it defines `_Z7doStuffi`, fragments that function into `.__part.1` and `.__part.2` unique sections, and also defines `main`.

## Important APIs/Data Structures
Runtime symbols include `_Z7doStuffi`, `_Z7doStuffi.__part.1`, `_Z7doStuffi.__part.2`, and `main`. The debug structures are a compile unit with `DW_AT_ranges`, subprogram DIEs that use `DW_FORM_rnglistx`, `.debug_rnglists` with two offset-table entries, and `.debug_addr` containing starts for both split parts and full functions. `.debug_str_offsets`, `.debug_str`, `.debug_abbrev`, and `.debug_line` complete the DWARF5 unit.

## Control Flow
The code path for `_Z7doStuffi` begins in the primary section, branches into one outlined part for the `if.then` path and another for `if.end`, then returns through normal epilogue code. `main` calls or references the do-stuff routine and returns. Debugger control flow resolves range-list indices to address-table entries, so a single subprogram DIE describes discontinuous code ranges.

## Dependencies
The file depends on x86-64 ELF unique sections, DWARF5 range-list encodings (`DW_RLE_startx_length`), address-index tables, and Itanium C++ ABI mangling. It is paired conceptually with the "other" multiple-range fixture to exercise multi-CU behavior.

## Integration Points
BOLT's function splitting, basic-block reordering, and debug-info rewriting are the key integration points. The fixture checks that BOLT can update range lists and address tables for subprogram DIEs covering multiple fragments rather than collapsing or dropping non-contiguous parts.

## Risks
The `.debug_rnglists` offsets and `.debug_addr` indices are tightly coupled. If a new code fragment or address entry is inserted without updating `DW_AT_ranges` operands, debug consumers may map source lines to the wrong fragment. Unique-section names also matter because BOLT and the linker may treat them as separate layout units.

## Test/Build Signals
Expected signals are successful assembly with multiple `.text._Z7doStuffi` contributions, a visible `main`, and DWARF dumps showing `DW_AT_ranges` for the compile unit and do-stuff subprogram. A post-BOLT signal is that all listed range entries still point to live relocated code fragments.
