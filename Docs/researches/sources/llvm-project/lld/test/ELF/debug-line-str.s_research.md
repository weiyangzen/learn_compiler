# Research: sources/llvm-project/lld/test/ELF/debug-line-str.s

## Purpose
Checks lld can report source locations from DWARF v5 line/string-offset data without crashing on a reduced clang 8 style object.

## Important APIs/Data Structures
Uses `.debug_line`, `.debug_line_str`-related string-offset structures, `.debug_abbrev`, `.debug_info`, and an unresolved jump to `_Z3foov` from `main`.

## Control Flow
The object is assembled with DWARF v5 and linked expecting an undefined `foo()`. FileCheck requires the diagnostic reference to `test.cpp:3` at `.text+0x1`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's DWARF v5 source-location reader, especially string-offset and line table interactions in error reporting.

## Risks
Malformed or older DWARF v5 encodings can trigger crashes or fallback-only object offsets if not handled defensively.

## Test/Build Signals
The undefined symbol diagnostic names `foo()`, reports `test.cpp:3`, and identifies the object offset `.text+0x1`.
