# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/gnu-ref-strp-alt.yaml

## Purpose
This YAML fixture creates an ELF object whose DWARF uses GNU alternate debug forms. It tests LLDB behavior for `DW_FORM_GNU_strp_alt` and `DW_FORM_GNU_ref_alt`.

## Important APIs/Data Structures
The key sections are `DWARF.debug_str`, `debug_abbrev`, and `debug_info`. The compile unit uses `DW_AT_name` with `DW_FORM_GNU_strp_alt`; a subprogram named `bar` uses `DW_AT_type` with `DW_FORM_GNU_ref_alt` and address range `0x1000-0x1100`.

## Control Flow
There is no executable control flow. LLDB loads the object and attempts to interpret alternate string and reference forms in the debug info.

## Dependencies
It depends on `yaml2obj` and LLDB's DWARF parser support for GNU alternate forms. Any test using it may also supply or intentionally omit alternate debug data.

## Integration Points
It integrates with DWARF symbol-file tests for alternate debug object references, string lookup, and type reference resolution.

## Risks
Alternate debug forms rely on external context; tests must be explicit about whether resolution should succeed or fail. Numeric offsets are easy to desynchronize from alternate debug data.

## Test and Build Signals
Successful use depends on the specific downstream expectation: either correct resolution through alternate debug data or a controlled diagnostic when alternate data is missing.
