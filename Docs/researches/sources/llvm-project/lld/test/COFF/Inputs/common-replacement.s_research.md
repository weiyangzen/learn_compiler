# Research: sources/llvm-project/lld/test/COFF/Inputs/common-replacement.s

## Purpose
Defines a concrete data symbol `foo` used to replace or override a common symbol in COFF tests.

## Important APIs/Data Structures
Contains global `foo` in `.data`, aligned to four bytes, initialized to `.long 42`.

## Control Flow
Assembler emits a regular definition; linker tests combine it with common declarations to check symbol resolution precedence.

## Dependencies
Depends on COFF assembly syntax and data-section emission.

## Integration Points
Used by tests for common symbol replacement and duplicate/common resolution.

## Risks
Changing `foo` or its section class stops exercising data-definition replacement. Alignment/value may be checked by tests.

## Test/Build Signals
Signals include successful assembly and linker symbol/value checks.
