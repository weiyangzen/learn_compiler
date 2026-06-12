# Research: sources/linux/lib/math/div64.c

## Purpose
This file provides generic 64-bit division and multiply-divide helpers, especially for architectures where native support or arch-specific assembly is absent. It covers unsigned and signed division variants, remainder-returning forms, iterative division, and 128-bit intermediate multiplication divided by a 64-bit divisor.

## Important APIs/Data Structures
For 32-bit long builds, it defines weak or fallback versions of `__div64_32`, `div_s64_rem`, `div64_u64_rem`, `div64_u64`, and `div64_s64` when not provided elsewhere. It always conditionally exposes `iter_div_u64_rem` and `mul_u64_add_u64_div_u64` unless the architecture or test harness overrides them. Internal helpers include `mul_u64_u64_add_u64`, `mul_u64_long_add_u64`, and `add_u64_long`.

## Control Flow
The 64/32 division fallback performs long division by reducing high bits and then subtracting shifted divisors. The 64/64 division path normalizes large divisors, estimates a quotient, decrements and corrects it if needed. `mul_u64_add_u64_div_u64` computes a 128-bit numerator from `a * b + c`, detects trivial and overflow cases, normalizes the divisor, and runs digit-wise long division using 16- or 32-bit quotient chunks.

## Dependencies
It depends on `linux/bitops.h`, `linux/math.h`, `linux/math64.h`, `linux/minmax.h`, and `linux/log2.h`. The implementation is sensitive to `BITS_PER_LONG`, compiler support for `__SIZEOF_INT128__`, and arch-provided macros that may suppress generic definitions.

## Integration Points
The APIs back kernel math macros such as `do_div`, `div_u64`, and higher-level helpers in `linux/math64.h`. `test_mul_u64_u64_div_u64.c` deliberately includes this file with macro renames to exercise generic implementations.

## Risks
Division by zero is intentionally allowed to fault in some paths. Overflow in `mul_u64_add_u64_div_u64` saturates to `~0ULL` when the exact quotient cannot fit. Correctness depends on normalization, quotient-estimate correction, and architecture-specific override contracts. Signed division must preserve C-style sign and remainder expectations.

## Test/Build Signals
This file is always built by `sources/linux/lib/math/Makefile`. Test coverage in the listed subset comes from `test_div64.c` for `do_div` behavior and `test_mul_u64_u64_div_u64.c` for multiply-divide and roundup-style cases.
