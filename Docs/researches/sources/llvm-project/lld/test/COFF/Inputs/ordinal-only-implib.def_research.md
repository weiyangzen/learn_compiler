# Research: sources/llvm-project/lld/test/COFF/Inputs/ordinal-only-implib.def

## Purpose
DEF file for an import library/export that uses an ordinal-only, noname export. It exercises import library generation for ordinal imports.

## Important APIs/Data Structures
Uses `LIBRARY test.dll` and `ByOrdinalFunction @ 1 NONAME` under `EXPORTS`.

## Control Flow
lld parses the export, assigns ordinal 1, suppresses exporting the name in the DLL export name table, and generates import library metadata capable of importing by ordinal.

## Dependencies
Depends on DEF parser support for ordinal syntax and `NONAME` semantics.

## Integration Points
Used with `hello64.asm` or other import tests that call `ImportByOrdinal`/ordinal-only imports.

## Risks
Whitespace around `@ 1` and the `NONAME` attribute are meaningful to parser coverage. Giving the export a name would no longer test ordinal-only behavior.

## Test/Build Signals
Expected checks show an import/export entry by ordinal 1 with no public export name for the function.

