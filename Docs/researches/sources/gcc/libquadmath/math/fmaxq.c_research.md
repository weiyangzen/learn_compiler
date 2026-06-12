# Research: sources/gcc/libquadmath/math/fmaxq.c

## Purpose
Provides `fmaxq`, the quad-precision maximum operation with IEEE-aware NaN handling and signaling-NaN propagation behavior.

## Important APIs/Data Structures
- `__float128 fmaxq(__float128 x, __float128 y)`: exported comparator.
- GCC comparison builtins: `__builtin_isgreaterequal`, `__builtin_isless`.
- `issignalingq` and `isnanq`: local quadmath classification helpers.

## Control Flow
- Returns `x` immediately for ordered `x >= y`.
- Returns `y` for ordered `x < y`.
- If the ordered comparisons fail, it checks for signaling NaNs and returns `x + y` to trigger the appropriate invalid behavior.
- Otherwise it treats quiet NaNs by preferring the non-NaN operand, falling back to `y` when only `x` is NaN.

## Dependencies
- Includes `quadmath-imp.h`.
- Depends on companion classification functions in the same math directory.

## Integration Points
- Used anywhere libquadmath needs the C99/C11 `fmax` semantics for `__float128`.
- Shares NaN conventions with `fminq.c`, so callers can expect symmetrical behavior.

## Risks
- Behavior depends on builtins preserving IEEE ordered/unordered semantics for quad values.
- The `x + y` signaling-NaN path is intentional but non-obvious; changing it can silently alter exception behavior.

## Test/Build Signals
- No self-test code is present; validation should focus on ordered comparisons, quiet NaNs, signaling NaNs, and signed zero tie cases.
- The implementation is tiny and glibc-derived, so regression risk is mostly semantic rather than algorithmic.
