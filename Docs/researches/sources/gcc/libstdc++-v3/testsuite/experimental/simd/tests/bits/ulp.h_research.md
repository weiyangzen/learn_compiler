# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/tests/bits/ulp.h

## Purpose
- Shared numerical helper for the experimental SIMD tests. It computes scalar or lane-wise ULP distance, including zero, denormal, infinity, and NaN handling, so math tests can express approximate equality in a form that still pinpoints lane-level deviations.

## Important APIs/Data Structures
- `vir::test::value_type_t<T>` deduces the scalar value type for scalar and SIMD-like inputs.
- `vir::test::ulp_distance` computes absolute lane distance in ULP units for floating-point inputs and absolute difference for integral inputs.
- `vir::test::ulp_distance_signed` preserves the sign of the deviation so diagnostics can show whether the tested value undershot or overshot the reference.
- The implementation relies on `std::experimental::where` to rewrite only selected lanes when handling zeros, infinities, and denormals.

## Control Flow
- Control flow splits first on whether the underlying value type is floating-point or integral.
- The floating-point path snapshots current FP exceptions, rewrites edge lanes with `where(...)`, computes a scaled distance using `frexp`/`ldexp`, then restores the prior exception state for unrelated flags.
- The integral path is intentionally simple and returns an absolute difference, making the helper safe for non-floating SIMD tests that still want distance-like diagnostics.

## Dependencies
- The file directly includes `<cmath>`, `<experimental/simd>`, `<type_traits>`, `<cfenv>`.

## Integration Points
- This header is an internal integration point for the experimental SIMD testsuite: many sibling tests rely on its semantics even though it is not itself a standalone test program.

## Risks
- Floating-point environment sensitivity is a real risk here: host exception behavior and excess precision can change results if the helper logic regresses.

## Test/Build Signals
- No explicit DejaGnu directive is in this file; it relies on surrounding harness conventions for instantiation and execution.
- The file contains 0 visible assertion-style checks/macros, which is a useful proxy for whether it is runtime-heavy, compile-only, or mostly a helper header.
