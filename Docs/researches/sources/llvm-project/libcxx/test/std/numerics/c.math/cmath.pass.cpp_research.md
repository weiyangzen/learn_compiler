# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/cmath.pass.cpp

## Purpose
This large libc++ conformance test validates the `<cmath>` overload set. It checks return types, integer-to-floating promotions, C suffix overloads, selected runtime values, and argument-dependent lookup behavior for many C and C++ math functions.

## Important APIs/Data Structures
The file covers functions such as `abs`, trigonometric and hyperbolic functions, exponent/log functions, classification/comparison functions, rounding functions, `hypot`, `lerp`, `nextafter`, `nexttoward`, `remquo`, `scalbn`, and `tgamma`. `Value<T, N>` models convertible values. `Ambiguous` is a user-defined ADL type with matching free functions for nearly every tested math name. `has_abs` detects whether unsigned `std::abs` calls are viable.

## Control Flow
Each `test_*` function contains `static_assert`s on `decltype(...)` for float, double, long double, integer, and suffix forms such as `sinf` or `acosl`. Many also assert one simple runtime identity, for example `cos(0) == 1`, `sqrt(1) == 1`, or `nextafter(0, 1)` equals the smallest subnormal. `main()` calls every `test_*` function sequentially.

## Dependencies
The file includes `<cmath>`, `<array>`, `<cassert>`, `<limits>`, `<type_traits>`, `<utility>`, plus libc++ helpers `fp_compare.h`, `test_macros.h`, `hexfloat.h`, `truncate_fp.h`, and `type_algorithms.h`.

## Integration Points
This is a broad public-header integration test for libc++ `<cmath>`. It is marked `XFAIL: LLVM-LIBC-FIXME` because some long double math functions are missing in that configuration.

## Risks
The test is intentionally broad, so failures may reflect platform math-library availability rather than libc++ declarations. ADL checks guard against `std` overloads interfering with user-defined functions. Floating comparisons use exact values only where stable.

## Test/Build Signals
Passing indicates correct declaration exposure, overload resolution, suffix function availability, ADL isolation, and baseline runtime math behavior across the `<cmath>` surface.
