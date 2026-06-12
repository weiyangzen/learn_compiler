# Research: sources/gcc/libquadmath/math/fminq.c

## Purpose
Provides `fminq`, the quad-precision minimum operation with IEEE-aware NaN and signaling-NaN handling.

## Important APIs/Data Structures
- `__float128 fminq(__float128 x, __float128 y)`: exported minimum routine.
- GCC comparison builtins: `__builtin_islessequal`, `__builtin_isgreater`.
- `issignalingq` and `isnanq`: quadmath helpers used for unordered cases.

## Control Flow
- Returns `x` when `x <= y` is ordered and true.
- Returns `y` when `x > y` is ordered and true.
- If the comparison is unordered, signaling NaNs are detected first and force the `x + y` path.
- Quiet-NaN cases select the non-NaN operand; if only `y` is NaN the function returns `x`.

## Dependencies
- Includes `quadmath-imp.h`.
- Uses local classification helpers defined elsewhere in `libquadmath/math`.

## Integration Points
- Complements `fmaxq` and is part of the standard quadmath comparison surface.
- Callers relying on IEEE exceptions depend on the signaling-NaN branch staying intact.

## Risks
- Semantics are easy to break if someone replaces the implementation with a plain comparison wrapper.
- Signed-zero behavior is delegated to the builtin comparisons and NaN fallback order.

## Test/Build Signals
- Regression tests should target ordered numbers, both quiet and signaling NaNs, and zero-sign corner cases.
- The file is a small glibc-derived semantic shim, not a numerically heavy approximation routine.
