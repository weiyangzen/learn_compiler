# Research: sources/llvm-project/flang/lib/Evaluate/fold-complex.cpp

## Purpose

`fold-complex.cpp` folds complex-result intrinsic functions and complex constructors. It connects generic folding helpers, host runtime wrappers, matrix/reduction folding, and complex scalar construction.

## Important APIs and Data Structures

- `FoldIntrinsicFunction<Complex KIND>()` dispatches complex intrinsics by name.
- `FoldOperation(ComplexConstructor<KIND>)` folds complex constructors when real and imaginary parts are constants.
- `Scalar<TypeCategory::Complex>` and its `Part` real type provide folded scalar values.
- `SpecificIntrinsic`, `FunctionRef`, and `ActualArguments` drive intrinsic identification and argument access.

## Control Flow

The intrinsic folder routes elementary transcendental functions through host runtime wrappers when available, warning when a host wrapper cannot be used. It folds `conjg` elementally, handles `cmplx` specially for complex and non-complex first arguments, preserves optional second-argument semantics when needed, and delegates `dot_product`, `matmul`, `product`, and `sum` to shared folding helpers. Constructor folding applies elementwise array folding first, then builds a complex constant and propagates inexact literal-conversion metadata from either real part.

## Dependencies

This file depends on `fold-implementation.h`, `fold-matmul.h`, and `fold-reduction.h`. It also depends indirectly on host runtime wrappers, scalar complex arithmetic, argument unwrapping, optional-argument analysis, and conversion helpers such as `ToReal` and `ConvertToType`.

## Integration Points

Complex folding is used by constant expressions, initialization, intrinsic evaluation, and array reductions. Host runtime availability is configured by the Evaluate build and affects which complex math intrinsics fold. The optional-argument guard in `cmplx` preserves lowering semantics for absent optional actuals.

## Risks

Host runtime folding can vary by platform and available libraries, so diagnostics and folded values may differ across builds. Folding `CMPLX` into a constructor when the imaginary argument may be absent would lose optional semantics, and this file explicitly avoids that. Inexact literal metadata must propagate from either part or real-widening diagnostics can be lost.

## Test and Build Signals

Tests should cover complex transcendental folding with and without host support, `conjg`, `cmplx` with complex and non-complex arguments, optional imaginary arguments, complex constructors, array elementwise constructors, `dot_product`, `matmul`, `product`, and `sum`. Build signals include successful instantiation for all complex kinds.
