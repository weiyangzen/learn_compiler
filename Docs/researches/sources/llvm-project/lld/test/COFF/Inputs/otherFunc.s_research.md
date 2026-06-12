# Research: sources/llvm-project/lld/test/COFF/Inputs/otherFunc.s

## Purpose
Defines simple local implementations of `otherFunc` and `MessageBoxA`. It provides substitute functions for tests that need these symbols without real Windows import libraries.

## Important APIs/Data Structures
Global symbols `otherFunc` and `MessageBoxA` in `.text`, each returning with `ret`.

## Control Flow
When linked, these definitions satisfy references that might otherwise resolve from imports, allowing tests to isolate symbol resolution or export behavior.

## Dependencies
Depends on COFF assembly and architecture-compatible return instruction.

## Integration Points
Used by import/export or hello-style tests as a local provider object.

## Risks
Defining `MessageBoxA` locally changes import behavior intentionally; using it in the wrong test can mask missing import library coverage.

## Test/Build Signals
Expected signals are resolved references to `otherFunc` and/or `MessageBoxA` without importing the real DLL symbol.

