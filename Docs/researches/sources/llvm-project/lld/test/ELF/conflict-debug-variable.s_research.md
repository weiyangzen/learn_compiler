# Research: sources/llvm-project/lld/test/ELF/conflict-debug-variable.s

## Purpose
Verifies duplicate variable diagnostics use DWARF variable metadata for both `.bss` and `.data` symbols and continue to do so with `--strip-debug`.

## Important APIs/Data Structures
Contains hand-written DWARF for external variables `foo` and `bar`, with `DW_AT_name`, `DW_AT_decl_file`, `DW_AT_decl_line`, type, and `DW_OP_addr` locations.

## Control Flow
`llvm-dwarfdump` first proves the input variable DIEs are shaped as intended. Linking the object twice fails and FileCheck requires `bar` at `1.c:2` and `foo` at `1.c:1`; the same duplicate check is repeated with `--strip-debug`.

## Dependencies
Requires x86, `llvm-mc`, `llvm-dwarfdump`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's symbol conflict reporting, DWARF variable-to-symbol matching, `.bss`/`.data` location interpretation, and diagnostics before debug stripping.

## Risks
Diagnostic lookup may miss symbols in NOBITS sections, use the wrong line, or be accidentally disabled by strip-debug handling.

## Test/Build Signals
Input DWARF shows the expected variable DIEs; duplicate errors include source lines and both symbol and section-offset locations.
