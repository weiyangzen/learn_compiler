# Research: sources/llvm-project/lld/test/ELF/conflict-debug-variable2.s

## Purpose
Tests duplicate variable diagnostics with a different DWARF encoding style, including path canonicalization from an absolute compile path to `test.c`.

## Important APIs/Data Structures
Uses DWARF variable DIEs for `foo` and `bar` with `DW_FORM_flag_present`, `DW_FORM_data1`, and `DW_FORM_exprloc` attributes pointing at data locations.

## Control Flow
The file is assembled, dumped to confirm variable metadata, then linked against itself. FileCheck requires duplicate errors for `bar` and `foo` with normalized `test.c:2` and `test.c:1` lines.

## Dependencies
Requires x86, `llvm-mc`, `llvm-dwarfdump`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers the same lld duplicate-symbol DWARF enrichment path as `conflict-debug-variable.s`, but with alternate DWARF forms and file-path handling.

## Risks
Changing DWARF form parsing can silently degrade diagnostics or attach the wrong variable DIE to a conflicting symbol.

## Test/Build Signals
Dwarfdump shows the intended variable DIEs, and the duplicate link reports `bar` and `foo` at the checked `test.c` lines.
