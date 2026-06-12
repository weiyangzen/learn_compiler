# Research: sources/linux/include/linux/unroll.h

## Purpose
This header provides compiler loop-unroll hints and preprocessor expansion helpers for fixed-count macro unrolling.

## Important APIs/Data Structures
Loop attributes are `unrolled`, `unrolled_count(n)`, `unrolled_full`, and `unrolled_none`. `UNROLL(N, MACRO, args...)` expands a macro for indices zero through `N - 1`, with implementations provided through `__UNROLL_0` to `__UNROLL_20`.

## Control Flow
Compile-time conditionals choose Clang pragmas or GCC pragmas. Runtime control flow is unaffected except through compiler optimization decisions.

## Dependencies
It includes `linux/args.h` for concatenation support and checks `CONFIG_CC_IS_CLANG`.

## Integration Points
Performance-sensitive loops and generated repeated code can include this header to request unrolling without hand-writing repeated statements.

## Risks
Unroll hints can increase object size or hurt performance. `UNROLL` only supports counts defined in the header, and macro arguments must be side-effect safe for repeated expansion.

## Test/Build Signals
Build signals include GCC and Clang compilation. Performance counters, object-size changes, and generated assembly validate whether hints behave as intended.
