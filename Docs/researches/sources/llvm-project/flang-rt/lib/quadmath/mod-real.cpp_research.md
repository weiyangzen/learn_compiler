# Research: sources/llvm-project/flang-rt/lib/quadmath/mod-real.cpp

## Purpose

`mod-real.cpp` exports the REAL(16) `MOD` intrinsic runtime entry.

## Important APIs/Data Structures

`ModReal16(F128Type x, F128Type p, const char *sourceFile, int sourceLine)` is exported and returns `RealMod<false>(x, p, sourceFile, sourceLine)`.

## Control Flow

The entry delegates to the shared numeric template, which checks zero divisor, handles NaN/infinity cases, attempts exact integer remainder when possible, and otherwise performs a precision-preserving real remainder algorithm.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, `RealMod` from `numeric-templates.h`, and `Terminator` diagnostics via source location arguments.

## Integration Points

Lowered REAL(16) `MOD` calls use this symbol so modulo semantics are shared with other real kinds while using REAL(16) math traits.

## Risks

Fortran `MOD` signed-zero behavior differs from `MODULO`; this entry must pass `false`. Divisor zero crashes unless caller has handled status elsewhere.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover positive/negative operands, signed-zero results, zero divisor diagnostics, NaNs, infinities, and large-magnitude precision cases.
