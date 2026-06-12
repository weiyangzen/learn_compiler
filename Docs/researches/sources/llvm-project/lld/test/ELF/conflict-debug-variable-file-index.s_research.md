# Research: sources/llvm-project/lld/test/ELF/conflict-debug-variable-file-index.s

## Purpose
Ensures duplicate-symbol diagnostics do not misreport source locations when DWARF line/file indexes are not usable for the variable DIE.

## Important APIs/Data Structures
Defines duplicate data symbol `foo` with DWARF variable/debug metadata that includes file index edge cases.

## Control Flow
The object is linked against itself and must fail. FileCheck uses `--implicit-check-not=error:` to ensure only the intended duplicate symbol error is emitted and that lld falls back to object/section locations.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`.

## Integration Points
Targets lld's duplicate-symbol diagnostic enrichment from DWARF variable DIEs and fallback behavior when file indexes are invalid or unavailable.

## Risks
Incorrect DWARF lookup can print bogus source paths, crash while indexing file tables, or emit extra diagnostics.

## Test/Build Signals
The error names `foo` and reports definitions at object symbol/`.bss+0x0` locations without additional errors.
