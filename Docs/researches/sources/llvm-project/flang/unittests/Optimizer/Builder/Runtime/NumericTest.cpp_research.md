# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/NumericTest.cpp

## Purpose
This GoogleTest validates runtime-call generation for numeric real intrinsics such as exponent extraction, fraction, nearest, reciprocal relative spacing, scale, set exponent, and spacing.

## Important APIs/Data Structures
- Runtime generators include `genExponent`, `genFraction`, `genNearest`, `genRRSpacing`, `genScale`, `genSetExponent`, and `genSpacing`.
- Helper functions parameterize checks over real types and expected runtime symbols.
- `RuntimeCallTest` provides common real types `f32Ty`, `f64Ty`, `f80Ty`, and `f128Ty`.
- `checkCallOp()` validates call operations and arity.

## Control Flow
The tests create undefined real values and integer arguments as needed, invoke each generator for several real kinds, and check runtime symbols such as `_FortranAExponent4`, `_FortranAFraction8`, `_FortranANearest16`, `_FortranARRSpacing10`, `_FortranAScale4`, `_FortranASetExponent16`, and `_FortranASpacing8`.

## Dependencies
The file includes `Runtime/Numeric.h`, the shared runtime-call base, and GoogleTest. It relies on FIR/MLIR real type creation from the fixture.

## Integration Points
Numeric runtime builders are used by lowering of Fortran elemental numeric inquiry/manipulation intrinsics. They must choose the runtime entry point that matches the result and operand kind.

## Risks
The expected runtime suffixes encode kind-specific ABI conventions. The tests do not run numeric calculations; they only verify call generation.

## Test/Build Signals
Included in `FlangOptimizerTests`. Passing means numeric runtime builders select the expected runtime symbols for the covered real kinds.
