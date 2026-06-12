# Research: sources/llvm-project/flang/test/Lower/location1.inc

## Purpose
Provides an include-file fixture with literal Fortran text `print *, 'from location.inc'` for parser/lowering/location tests.

## Important APIs/Data Structures
The data is plain included source text; no functions or types are defined unless present in the snippet.

## Control Flow
The parent Fortran test includes this file, and the compiler records or processes its contents as part of the including source.

## Dependencies
Depends on include-file resolution and source provenance tracking in the parent test.

## Integration Points
Integrated with tests for include handling, source locations, or conditional OpenMP include behavior depending on the directory.

## Risks
Risks include whitespace-sensitive source location changes and path/name changes breaking include resolution.

## Test/Build Signals
Test signal is the parent lit test checking source locations, parser behavior, or successful execution/diagnostics.
