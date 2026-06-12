# Research: sources/llvm-project/lld/test/COFF/Inputs/failmismatch2.ll

## Purpose
Provides the second side of a `/FAILIFMISMATCH` conflict test and a caller of `?f@@YAHXZ`.

## Important APIs/Data Structures
Defines `main`, declares `?f@@YAHXZ`, calls it, and embeds `/FAILIFMISMATCH:"TEST=2"` in linker options metadata.

## Control Flow
Compilation emits a reference to `f` and a conflicting directive; linking with the first fixture resolves the function but reports mismatch.

## Dependencies
Depends on LLVM IR and COFF directive lowering.

## Integration Points
Pairs with `failmismatch1.ll` in COFF directive validation tests.

## Risks
Changing `TEST=2` to match would eliminate the intended error. Removing the call could alter symbol-resolution coverage.

## Test/Build Signals
Signals are successful IR compilation and expected linker mismatch diagnostic.
