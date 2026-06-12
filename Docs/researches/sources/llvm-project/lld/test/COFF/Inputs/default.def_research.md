# Research: sources/llvm-project/lld/test/COFF/Inputs/default.def

## Purpose
Provides a minimal module-definition file exporting symbol `f`.

## Important APIs/Data Structures
Contains `EXPORTS` followed by `f`.

## Control Flow
The linker reads the `.def` file and adds `f` to the export table with default attributes.

## Dependencies
Depends on COFF/PE module-definition parsing.

## Integration Points
Used by tests that need a simple explicit export list.

## Risks
Renaming the symbol affects many possible export tests. The minimal syntax intentionally avoids extra attributes.

## Test/Build Signals
Signal is successful lld-link parsing and expected export-table entry.
