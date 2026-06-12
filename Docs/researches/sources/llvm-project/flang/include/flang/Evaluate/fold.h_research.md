# Research: sources/llvm-project/flang/include/flang/Evaluate/fold.h

## Purpose
This header exposes the main expression folding entry points and scalar constant extraction helpers. It connects expression tree rewrite machinery to callers that need folded constants, integer values, and logical values.

## Important APIs/data structures
`Fold(FoldingContext&, Expr<T>&&)` rewrites an expression in place through `Expr<T>::Rewrite`. There are overloads for `characteristics::TypeAndShape` and `std::optional<A>`.

`UnwrapConstantValue<T>` extracts `Constant<T>` through optional parentheses. `GetScalarConstantValue<T>` returns a scalar value from a folded scalar constant. `ToInt64` converts folded integer, unsigned, generic, or actual-argument expressions to host `int64_t`. `ToLogical` extracts constant logical truth from `LogicalResult`.

## Control flow
The folding path is intentionally move-based: callers pass rvalue expressions and receive rewritten expressions. Extraction helpers recursively strip parentheses, then inspect constants. Optional overloads propagate nullopt without folding.

## Dependencies
The header includes `common.h`, `constant.h`, `expression.h`, `tools.h`, and `type.h`, and forward-declares `characteristics::TypeAndShape`.

## Integration points
Most semantic checks and shape utilities call `Fold` before trying to inspect constant values. `fold-designator.h` uses `ToInt64` for folded substring and bound values. Intrinsic and initialization paths rely on scalar extraction to reduce expressions to compile-time values.

## Risks
`ToInt64` assumes the expression has already been folded when folding is necessary; callers that skip this can silently fail to extract values. Extraction only skips parentheses, not arbitrary conversions, except through other helper layers in `tools.h`.

## Test/build signals
Tests should verify folding preserves type/rank, optional folding behavior, parenthesized constant extraction, signed and unsigned integer extraction, generic expression extraction, actual argument extraction, and logical scalar extraction.
