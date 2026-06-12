# Research: sources/llvm-project/lld/test/COFF/Inputs/library2.def

## Purpose
Small DEF file defining a second DLL/library namespace with export `function2`. It supports tests involving multiple import libraries or DEF inputs.

## Important APIs/Data Structures
Uses `LIBRARY library2`, `EXPORTS`, and a single export `function2`.

## Control Flow
The linker parses the file and creates one export/import-library entry under the `library2` DLL name.

## Dependencies
Depends on lld's DEF parser and export/import library generation.

## Integration Points
Often paired with `library.def` to verify multiple libraries do not conflate DLL names or exports.

## Risks
Renaming the library or function can hide bugs in multi-library tests by matching another fixture accidentally.

## Test/Build Signals
Validation should show a distinct `library2` output/import library containing `function2`.

