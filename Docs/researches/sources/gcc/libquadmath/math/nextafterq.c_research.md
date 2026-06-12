# Research: sources/gcc/libquadmath/math/nextafterq.c

## Purpose
Implements `nextafterq`, stepping from `x` to the adjacent representable quad value in the direction of `y`.

## Important APIs/Data Structures
- `__float128 nextafterq(__float128 x, __float128 y)`: exported stepping primitive.
- `GET_FLT128_WORDS64` and `SET_FLT128_WORDS64`: direct bit editing.
- `math_opt_barrier`, `math_force_eval`, and `errno = ERANGE`.

## Control Flow
- Detects NaNs first and returns `x + y`.
- Returns `y` immediately when `x == y`.
- For zero `x`, fabricates the signed minimum subnormal toward `y`, forces underflow, and returns it.
- Otherwise increments or decrements the raw 128-bit payload depending on the relative ordering of `x` and `y`, with separate logic for positive and negative `x`.
- After stepping, it detects overflow or subnormal underflow by inspecting the exponent field, forces the corresponding exception side effect, and sets `errno`.

## Dependencies
- Includes `quadmath-imp.h`.
- Relies on bit-level ordering matching IEEE-128 sign/magnitude layout.

## Integration Points
- Core utility for algorithms that need ulp stepping or neighborhood scans around representable values.
- Its exception side effects are part of libm-visible behavior that callers may depend on.

## Risks
- Raw increment/decrement of the split high/low words is representation-sensitive.
- The zero special case must preserve the target sign and underflow signaling.

## Test/Build Signals
- The file is a classic bit-stepping implementation with explicit overflow/underflow forcing.
- Tests should cover NaNs, equal inputs, stepping away from zero, stepping across subnormal/normal boundaries, and both overflow directions.
