# Research: sources/llvm-project/lld/test/COFF/Inputs/extension.def

## Purpose
Provides a module-definition file with a library name containing an extension and one export.

## Important APIs/Data Structures
Contains `LIBRARY library.ext` and `EXPORTS f`.

## Control Flow
The linker parses the library name and export list, using the library directive for output/import-library naming behavior.

## Dependencies
Depends on COFF module-definition parser.

## Integration Points
Used by tests for `.def` `LIBRARY` handling, especially names with periods.

## Risks
Removing `.ext` would stop testing extension handling. Export `f` is the minimal symbol payload.

## Test/Build Signals
Signal is successful parsing and expected DLL/import-library naming or export output.
