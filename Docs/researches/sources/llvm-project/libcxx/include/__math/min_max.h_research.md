# Research: sources/llvm-project/libcxx/include/__math/min_max.h

## Purpose
Defines internal overloads for floating min/max functions `fmax` and `fmin`.

## Important APIs/Data Structures
Provides `float`, `double`, `long double`, and mixed arithmetic overloads using `__promote_t`. Functions are marked `[[nodiscard]]`.

## Control Flow
Exact floating overloads call `__builtin_fmax*` and `__builtin_fmin*`. Mixed arithmetic templates promote both operands, cast them to the promoted type, and dispatch back into the selected overload.

## Dependencies
Uses `__config`, arithmetic SFINAE traits, `is_same`, and promotion traits.

## Integration Points
Used by other math headers, notably `hypot.h`, and by public `<cmath>` overload export.

## Risks
`fmax`/`fmin` have NaN and signed-zero semantics that differ from ordinary comparisons. Promotion changes can affect mixed integer/floating calls.

## Test/Build Signals
Tests should cover NaN preference rules, signed zeros, mixed arithmetic return types, and all floating widths.
