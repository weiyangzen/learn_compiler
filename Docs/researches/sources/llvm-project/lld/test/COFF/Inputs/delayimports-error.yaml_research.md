# Research: sources/llvm-project/lld/test/COFF/Inputs/delayimports-error.yaml

## Purpose
Provides a data symbol fixture used to trigger invalid delay-import scenarios.

## Important APIs/Data Structures
Defines AMD64 `.data` with eight zero bytes, a static section symbol, and external `datasym` at offset zero.

## Control Flow
The object is linked in tests that request delay import behavior on a data symbol, causing the linker to emit an expected error.

## Dependencies
Depends on COFF YAML and delay-import validation in the COFF linker.

## Integration Points
Integrated into COFF delay-import negative tests.

## Risks
If `datasym` becomes a function or section characteristics change, the intended error may disappear.

## Test/Build Signals
Signals are successful `yaml2obj` conversion and expected linker diagnostic for delay importing data.
