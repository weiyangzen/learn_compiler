# Research: sources/llvm-project/flang/lib/Evaluate/fold-reduction.cpp

## Purpose

This file provides the non-template validation helpers used by the reduction folding templates in `fold-reduction.h`. It validates constant `DIM=` arguments and folds/checks constant `MASK=` arguments for reduction intrinsics.

## Important APIs/Data Structures

- `CheckReductionDIM(std::optional<int> &dim, FoldingContext &, ActualArguments &, std::optional<int> dimIndex, int rank)` validates the optional `DIM=` argument for reductions.
- `GetReductionMASK(std::optional<ActualArgument> &maskArg, const ConstantSubscripts &shape, FoldingContext &)` folds a mask argument to `Constant<LogicalResult>` and checks conformance with the array shape.
- `Folder<SubscriptInteger>` folds `DIM=` values.
- `Folder<LogicalResult>` folds `MASK=` values.

## Control Flow

`CheckReductionDIM()` first treats an absent `DIM=` slot or absent argument as no dimension reduction and clears `dim`. If a `DIM=` argument exists, it folds it as `SubscriptInteger`, requires a scalar constant, checks that the value is between one and the array rank inclusive, and stores the one-based dimension value. Bad or non-scalar/non-constant dimensions return false after emitting a diagnostic for out-of-range constants.

`GetReductionMASK()` folds the mask to default logical result kind, then calls `CheckConformance()` with right-scalar-expandable semantics against the array shape. Nonconforming masks are rejected by returning null. Absent or non-constant masks also produce null, and callers decide whether that means fallback or error.

## Dependencies

This file includes only `fold-reduction.h`, which supplies declarations and brings in the shared folding implementation. It depends on `FoldingContext`, `ActualArguments`, `ConstantSubscripts`, `LogicalResult`, `Folder<T>`, `CheckConformance()`, and diagnostic messages.

## Integration Points

`ProcessReductionArgs()` in `fold-reduction.h` calls both helpers before constructing `ArrayAndMask<T>`. Integer, real, logical, and other type-specific folders indirectly depend on these functions for `SUM`, `PRODUCT`, `COUNT`, `ALL`, `ANY`, `PARITY`, `IALL`, `IANY`, `IPARITY`, `MAXVAL`, `MINVAL`, and `NORM2`. `LocationHelper` in `fold-integer.cpp` also calls `GetReductionMASK()` and `CheckReductionDIM()` for location intrinsics.

## Risks

The dimension value is deliberately stored as one-based in this reduction path, while other bound helpers sometimes convert to zero-based indices. Callers must consistently subtract one only where expected. Returning null for several mask cases requires callers to distinguish absent masks from present but non-constant masks by inspecting the original argument. Conformance handling relies on `RightScalarExpandable`; changing scalar mask rules would affect many reduction folds.

## Test/Build Signals

Tests should cover reductions with absent `DIM=`, valid scalar constant `DIM=`, out-of-range `DIM=`, nonconstant `DIM=` fallback, scalar masks, conforming array masks, nonconforming masks, and masked reductions with all-false masks. Build signals are normal linkage for template users in translation units that include `fold-reduction.h`.
