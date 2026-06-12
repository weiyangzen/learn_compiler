# Research: sources/llvm-project/flang/lib/Evaluate/fold-integer.cpp

## Purpose

This file implements integer and unsigned intrinsic folding plus integer-valued inquiry folding. It handles array bounds, coarray bounds, count/location reductions, bit operations, numeric model inquiries, integer conversions, selected kind inquiries, size/shape/storage inquiries, type parameter inquiry folding, and `ToInt64()` extraction helpers.

## Important APIs/Data Structures

- `PackageConstantBounds<T>()` packages `ConstantSubscripts` as either a scalar integer constant or rank-one integer array.
- `CheckDimArg()` and `CheckCoDimArg()` validate constant `DIM=` arguments for bounds and coarray bounds.
- `GetConstantArrayBoundHelper` extracts lower and upper bounds from constant arrays, including special handling for parenthesized array expressions.
- `LBOUND()`, `UBOUND()`, and `COBOUND()` fold bounds inquiries when rank, symbols, or constant shapes make answers available.
- `CountAccumulator` and `FoldCount()` fold `COUNT()` using reduction infrastructure.
- `LocationHelper`, `FoldLocationCall()`, and `FoldLocation()` fold `FINDLOC`, `MAXLOC`, and `MINLOC` across supported intrinsic types.
- `FoldBitReduction()` handles `IALL`, `IANY`, and `IPARITY`.
- `FoldIntrinsicFunctionCommon()` centralizes integer and unsigned intrinsic cases shared between categories.
- `FoldIntrinsicFunction<Integer>` and `FoldIntrinsicFunction<Unsigned>` implement category-specific dispatch.
- `FoldOperation(TypeParamInquiry &&)` substitutes parameterized derived type parameters when known.
- `ToInt64()` overloads extract scalar integer/unsigned values from typed expressions and actual arguments.

## Control Flow

The generic function-reference dispatch in `fold-implementation.h` forwards integer and unsigned `FunctionRef<T>` nodes here. Dispatch begins with `FoldIntrinsicFunctionCommon()` for shared operations such as bit model inquiries, bit manipulation, reductions, `MATMUL`, min/max, product, sum, and shifts. Integer-only dispatch then handles numeric conversions, character index inquiries, bounds, kind/len, location reductions, modulo variants, selected kind queries, shape/size/storage inquiries, and target-specific storage constants. Unsigned-only dispatch is smaller and folds `HUGE`, `MOD`, and `MODULO`.

Array inquiry flow typically unwraps the array expression, validates `DIM=`, consults symbol-derived bounds when possible, falls back to constant array bounds or context-free shape, and returns an integer expression converted to the requested result kind. Reduction and location intrinsics first fold input arrays and masks, then iterate constant elements through accumulator-style helpers.

## Dependencies

This file includes `fold-implementation.h`, `fold-matmul.h`, `fold-reduction.h`, and `flang/Evaluate/check-expression.h`. It relies on the shared folder, reduction, matmul, scalar integer/unsigned operations, character utilities, shape helpers, semantic symbol queries, target characteristics, and diagnostic messages.

## Integration Points

The file provides the integer and unsigned `FoldIntrinsicFunction()` definitions declared in `fold-implementation.h`. It calls `FoldMatmul()` from `fold-matmul.h` and reduction helpers from `fold-reduction.h`. It also exports `ToInt64()` behavior used by `fold.cpp`, transformational folders in `fold-implementation.h`, and dimension or size handling elsewhere in the subset.

## Risks

Bounds folding is sensitive to assumed-rank and assumed-size arrays; folding too aggressively can hide runtime errors. `DIM=` validation uses one-based Fortran values but internal loops use zero-based indices in some helpers and one-based values in reduction helpers, so off-by-one mistakes are high risk. Location reductions have nuanced `BACK=`, NaN, mask, and `DIM=` behavior. Bit intrinsics require exact range diagnostics for shift counts, positions, and sizes. Integer overflow warnings must be preserved without converting recoverable invalid operations into hard failures.

## Test/Build Signals

Useful test signals include frontend constant folding tests for `LBOUND`, `UBOUND`, `SIZE`, `SHAPE`, `COUNT`, `FINDLOC`, `MAXLOC`, `MINLOC`, all integer bit intrinsics, selected kind intrinsics, `MOD`/`MODULO` by zero warnings, character index intrinsics, and coarray bound inquiries. Build signals include successful instantiation of `ExpressionBase<SomeInteger>` and `ExpressionBase<SomeUnsigned>` and compatibility with all supported integer and unsigned kinds.
