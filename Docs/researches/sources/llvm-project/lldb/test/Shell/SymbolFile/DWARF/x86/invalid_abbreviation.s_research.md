# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/invalid_abbreviation.s

## Purpose
This hand-written DWARF test verifies LLDB reports useful errors for malformed abbreviation codes instead of crashing or silently accepting corrupt debug info.

## Important APIs/data structures
The assembly emits `.debug_abbrev` and two `.debug_info` contributions with intentionally invalid ULEB abbreviation encodings, including an oversized code and a code with no matching abbreviation.

## Control flow
`llvm-mc` assembles the object, LLDB opens it and exits, and stderr/stdout are checked for diagnostic messages.

## Dependencies
It requires x86 support, `llvm-mc`, `%lldb`, and `FileCheck`.

## Integration points
It covers DWARF DIE parsing, abbreviation-table lookup, corrupt-data diagnostics, and LLDB startup behavior when debug info is invalid.

## Risks
Parser changes can reintroduce crashes, emit nondiagnostic failures, or alter offsets in ways that make diagnostics less actionable.

## Test/build signals
Expected diagnostics mention abbreviation code `65536` being too big and invalid abbreviation code `47`, including the file/offset context requested by the check.
