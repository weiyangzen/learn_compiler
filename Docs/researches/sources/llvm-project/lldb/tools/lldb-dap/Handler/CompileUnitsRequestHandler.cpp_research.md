# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/CompileUnitsRequestHandler.cpp

## Purpose
Implements custom `compileUnits` request for listing compile-unit paths for a module.

## Important APIs/data structures
Uses `CompileUnitsArguments`, `CompileUnitsResponseBody`, `CompileUnit`, `SBModule`, and `SBCompileUnit`.

## Control flow
Iterates target modules, finds the one whose UUID string matches `moduleId`, converts each compile unit file spec to a path, and returns the list.

## Dependencies
Depends on `DAP`, protocol requests, `EventHelper`, request framework, and LLDB/POSIX path constants.

## Integration points
Consumes modules from the current DAP target and complements module listing/symbol inspection handlers.

## Risks
The handler declares optional arguments but dereferences `args`, so missing arguments would be unsafe. Module matching depends on UUID string equality.

## Test/build signals
Tests should include missing/invalid module IDs, modules with no compile units, and path extraction on platform path-length boundaries.
