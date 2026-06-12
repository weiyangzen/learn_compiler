# Research: sources/llvm-project/flang/include/flang/Evaluate/intrinsics-library.h

## Purpose
This header defines the abstraction for folding intrinsic functions by calling host runtime library wrappers.

## Important APIs/data structures
`HostRuntimeWrapper` is a callable that takes a `FoldingContext` and moved generic actual expressions, then returns a generic folded expression. `GetHostRuntimeWrapper` selects an available wrapper by intrinsic name, result dynamic type, and argument dynamic types.

The comments define the wrapper responsibilities: convert between host types and Fortran scalar abstractions, configure and clean up floating-point environment state, report floating-point errors through `FoldingContext`, and handle fallback conversions for half and x87-like formats where direct host runtime support may not exist.

## Control flow
Callers query `GetHostRuntimeWrapper`. If it returns a wrapper, they transfer arguments to the callable and receive an `Expr<SomeType>` result. If it returns nullopt, folding must use another implementation or leave the call unfurled.

## Dependencies
The header uses only standard functional, optional, string, and vector headers plus forward declarations of `FoldingContext`, `DynamicType`, `SomeType`, and `Expr`.

## Integration points
Intrinsic folding code can use this as a bridge from Evaluate expressions to libm/libpgmath-like host calls. It complements the pure constant arithmetic implementations in `integer.h`, `real.h`, and `complex.h`.

## Risks
Host runtime behavior can differ from target behavior in rounding, exceptions, available precision, and ABI. Wrapper selection must exactly match dynamic types to avoid invalid folding.

## Test/build signals
Tests should validate wrapper lookup for supported and unsupported intrinsic signatures, floating-point flag reporting, half/quad/x87 fallback conversion behavior, and that unavailable wrappers produce nullopt rather than incorrect folds.
