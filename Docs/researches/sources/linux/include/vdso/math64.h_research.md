# Research: sources/linux/include/vdso/math64.h

## Purpose
This header supplies 64-bit arithmetic helpers for vDSO time conversion without relying on full kernel math helpers.

## Important APIs/Data Structures
`__iter_div_u64_rem()` performs small iterative division and returns quotient/remainder. `mul_u64_u32_add_u64_shr()` computes `((a * mul) + b) >> shift`, using `unsigned __int128` when supported and a split 32-bit fallback otherwise. `mul_u32_u32()` is provided if absent.

## Control Flow
Time code uses these helpers to convert clock cycles to nanoseconds while avoiding overflow. The fallback path splits high/low words and accounts for addition overflow before shifting.

## Dependencies
It relies on kernel/vDSO integer typedefs and compiler builtins such as `__builtin_add_overflow`.

## Integration Points
It integrates with generic vDSO clock_gettime implementations and overflow-protected clocksource math.

## Risks
Shift values must be valid for the fallback math. Arithmetic precision is timekeeping-critical; small errors can affect clock monotonicity.

## Test/Build Signals
Signals include vDSO time tests across architectures with and without `__int128`, plus monotonicity and drift checks under high cycle deltas.
