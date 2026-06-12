# Research: sources/llvm-project/lld/test/COFF/Inputs/library.def

## Purpose
Module-definition file describing exports from a DLL named `library`. It covers ordinary function, alias, data, and constant export attributes.

## Important APIs/Data Structures
Uses DEF directives `LIBRARY library`, `EXPORTS`, `function`, `alias == function`, `data DATA`, and `constant CONSTANT`.

## Control Flow
lld parses the DEF file, creates export table entries, maps `alias` to `function`, and marks data/constant exports with the appropriate flags for import library generation or DLL output.

## Dependencies
Depends on lld-link DEF parser semantics and COFF export table/import library generation.

## Integration Points
Used by export and import-library tests that need a compact range of DEF export syntaxes.

## Risks
Whitespace around `==` and export attributes is parser-relevant test coverage; normalizing it can remove edge-case coverage.

## Test/Build Signals
Expected signals include exports named `function`, `alias`, `data`, and `constant`, with data/constant attributes reflected in generated import libraries or export metadata.

