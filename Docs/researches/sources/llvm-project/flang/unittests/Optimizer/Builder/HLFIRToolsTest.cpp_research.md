# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/HLFIRToolsTest.cpp

## Purpose
This GoogleTest file validates round-trip conversions between FIR extended values and HLFIR entity/value representations.

## Important APIs/Data Structures
- `flang/Optimizer/Builder/HLFIRTools.h` provides conversion helpers.
- `fir::ExtendedValue` variants represent scalar, array, character scalar, character array, and boxed character values.
- `hlfir` entity/value wrappers model high-level FIR values.
- `fir::FirOpBuilder`, `KindMapping`, and loaded dialects provide the test IR context.

## Control Flow
The fixture sets up a module and builder. Tests build representative FIR values, convert them to HLFIR forms, then convert back and verify the recovered extended value has the expected base, shape, lengths, and type information. Separate tests cover scalar, array, scalar character, character array, and boxed character array cases.

## Dependencies
The file includes HLFIR tools, BoxValue, FIRBuilder, KindMapping, InitFIR, and GoogleTest. It depends on FIR and HLFIR dialect registration.

## Integration Points
HLFIR tools bridge lowering phases that move between high-level Fortran expression representation and FIR values. This is important for expression lowering, temporaries, and runtime-call preparation.

## Risks
The conversion helpers encode subtle invariants around character length and array shape. Tests can break when HLFIR value categories or FIR extended-value variants are reorganized.

## Test/Build Signals
Included in `FlangOptimizerTests`. Passing indicates common FIR-to-HLFIR and HLFIR-to-FIR value conversions are lossless for the covered shapes.
