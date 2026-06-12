# Research: sources/llvm-project/flang/lib/Evaluate/fold-reduction.h

## Purpose

This header implements shared constant folding for reduction-style intrinsics. It provides `DOT_PRODUCT`, argument preprocessing for reductions, the generalized `DoReduction()` engine, and accumulator classes/functions for `MAXVAL`, `MINVAL`, `PRODUCT`, `SUM`, and logical/bit reductions.

## Important APIs/Data Structures

- `FoldDotProduct<T>()` folds rank-one vector dot products for complex, logical, integer, unsigned, and real categories.
- `ArrayAndMask<T>` bundles a folded constant array with a same-shape logical mask.
- `ProcessReductionArgs<T>()` folds the array argument, validates optional `DIM=`, folds or synthesizes a mask, and returns `ArrayAndMask<T>` if folding can proceed.
- `DoReduction<T, ACCUMULATOR, ARRAY>()` is the common reduction loop for scalar results or rank-reduced array results.
- `MaxvalMinvalAccumulator<T, ABS>`, `ProductAccumulator<T>`, `SumAccumulator<T>`, and `OperationAccumulator<T>` encapsulate category-specific accumulation.
- `FoldMaxvalMinval()`, `FoldProduct()`, and `FoldSum()` are reusable intrinsic folders invoked by type-specific files.

## Control Flow

Reduction folders call `ProcessReductionArgs()` with argument positions for array, `DIM=`, and `MASK=`. If the array is not a constant rank-one-or-higher value, `DIM=` is invalid, or a present mask cannot be folded/conformed, folding falls back to the original intrinsic. Otherwise, a logical mask array is built, using all true values when `MASK=` is absent.

`DoReduction()` then iterates in one of two modes. Without `DIM=`, it scans the entire array into a scalar element initialized from the identity. With `DIM=`, it removes the selected dimension from the result shape, iterates each result cell, scans the corresponding source dimension, and calls `Done()` after each result element. Accumulators define how unmasked source elements update the current result and how final correction or cleanup occurs.

## Dependencies

The header includes `fold-implementation.h`. It depends on `Folder<T>`, `MakeInvalidIntrinsic()`, `Fold()`, `PackageRelation()`, scalar arithmetic APIs, `Constant<T>` shape/subscript iteration, diagnostics, target rounding, and the non-template helpers `CheckReductionDIM()` and `GetReductionMASK()` implemented in `fold-reduction.cpp`.

## Integration Points

Integer folding uses these helpers for `COUNT`, bit reductions, location helper mask/dim handling, `SUM`, `PRODUCT`, `MAXVAL`, and `MINVAL`. Real folding uses them for reductions and `NORM2`. Logical folding uses `OperationAccumulator` for `ALL`, `ANY`, and `PARITY`. `FoldDotProduct()` is called by integer, real, logical, and likely complex dispatch code.

## Risks

`DoReduction()` stores `DIM=` as one-based and subtracts one internally, so callers must not pre-convert dimensions. Empty arrays and all-masked reductions must preserve identity semantics. `SUM` always uses Kahan correction for real/complex even though the global `useKahanSummation` constant is false for other transformational reductions; this distinction is intentional. `MAXVAL`/`MINVAL` for real handles NaN specially, and regressions could alter standard-visible results. Shape/lower-bound iteration must align array and mask subscripts exactly.

## Test/Build Signals

Tests should cover scalar and `DIM=` reductions, empty dimensions, scalar masks, all-false masks, integer overflow warnings for `SUM`/`PRODUCT`, real/complex overflow warnings, real NaN behavior in extrema, complex conjugation in `DOT_PRODUCT`, logical dot product, unsigned reductions, and shape preservation for rank-reduced results. Build signals include clean instantiation of all templated accumulators from the type-specific folding files.
