# Research: sources/llvm-project/lld/test/COFF/Inputs/named.def

## Purpose
Minimal DEF file naming DLL/library `library` and exporting `f`. It tests simple named import library or export creation.

## Important APIs/Data Structures
Uses `LIBRARY library`, `EXPORTS`, and export `f`.

## Control Flow
lld parses the library name and emits export/import metadata for symbol `f` under that DLL name.

## Dependencies
Depends on DEF parser and export/import library generation.

## Integration Points
Used by tests needing a simple named DLL import library, often with an object defining or referencing `f`.

## Risks
Because it is minimal, any name change directly changes expected DLL/export names.

## Test/Build Signals
Expected checks show an export/import entry for `f` associated with `library`.

