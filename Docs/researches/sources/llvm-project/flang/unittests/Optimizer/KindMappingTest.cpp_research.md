# Research: sources/llvm-project/flang/unittests/Optimizer/KindMappingTest.cpp

## Purpose
This unit test verifies FIR `KindMapping` defaults, command-line mapping string parsing, floating semantics lookup, duplicate-key behavior, malformed-input deaths, and default-kind overrides.

## Important APIs/Data Structures
Fixtures allocate `KindMapping` instances for default mappings, explicit mapping strings, conflicting mapping strings, and overridden default kinds. Tested APIs include `getIntegerBitsize()`, `getCharacterBitsize()`, `getLogicalBitsize()`, `getRealTypeID()`, `getComplexTypeID()`, `getFloatSemantics()`, and the default-kind accessors.

## Control Flow
Default tests query known kind numbers and fallback cases. Command-line tests parse a comma-separated kind map, check integer/logical/character bit sizes and LLVM floating type IDs, then verify duplicates do not retain the first value. Death tests construct invalid mapping strings and expect process termination.

## Dependencies
It depends on `flang/Optimizer/Dialect/Support/KindMapping.h`, gtest, LLVM APFloat semantics through the included mapping API, and minimal MLIR context forward declarations.

## Integration Points
The tested mapping controls how Fortran kind values lower into FIR/MLIR integer, logical, character, real, and complex storage types.

## Risks
Parsing accepts compact target configuration strings, so malformed input handling and duplicate-key behavior are fragile. Floating semantics must stay aligned with LLVM `APFloat` singleton semantics and target-specific kind defaults.

## Test/Build Signals
Passing gtests and death tests show that default mappings, explicit mappings, fallback mappings, and invalid mapping strings behave as expected.
