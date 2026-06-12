# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Numeric.h

## Purpose
`Runtime/Numeric.h` declares runtime-call builders for numeric intrinsic operations that are delegated to the Fortran runtime. It includes special real functions, modular arithmetic, nearest/spacing/scale, selected kind inquiries, and exponent manipulation.

## Important APIs/Data Structures
The APIs are `genErfcScaled`, `genExponent`, `genFraction`, `genMod`, `genModulo`, `genNearest`, `genRRSpacing`, `genScale`, `genSelectedCharKind`, `genSelectedIntKind`, `genSelectedLogicalKind`, `genSelectedRealKind`, `genSetExponent`, and `genSpacing`. They return MLIR values and accept operands for numeric arguments, kind/result type, and character kind names.

## Control Flow
Intrinsic lowering evaluates arguments, chooses direct MLIR/math lowering when available or calls these helpers for runtime-backed cases, then converts the returned MLIR value to the expected result type if needed.

## Dependencies
The header includes MLIR func ops and forward declares `fir::ExtendedValue` and `fir::FirOpBuilder`. It relies on runtime numeric entry points and FIR/MLIR numeric type conversion.

## Integration Points
`IntrinsicCall.h` includes this header and dispatches many numeric intrinsic generators to these APIs. The helpers complement inline MLIR math operation lowering for cases that require Fortran-specific runtime behavior.

## Risks
Result type and kind mapping must agree with Fortran kind semantics. Real-kind selection and long-double behavior can be target-sensitive. `MOD` and `MODULO` have distinct sign semantics and must not be interchanged.

## Test/Build Signals
Tests should cover each numeric intrinsic across integer and real kinds, including selected-kind edge cases and `MOD` versus `MODULO`. Runtime tests are important for IEEE-sensitive functions such as spacing, nearest, exponent, and set exponent.
