# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/hermite.pass.cpp

## Purpose
This test validates C++17 special math functions `std::hermite`, `std::hermitef`, and `std::hermitel`. It checks NaN/infinity handling, analytic low-order polynomials, recurrence relations, known roots, overflow behavior, and integer forwarding to double.

## Important APIs/Data Structures
Important helpers include `get_maximal_order<Real>()`, `sample_points<Real>()`, `CompareFloatingValues<Real>`, and `get_roots<T>(unsigned)`. `TestFloat` runs floating-point coverage, while `TestInt` verifies integer overloads. The APIs under test are `std::hermite`, `std::hermitef`, and `std::hermitel`.

## Control Flow
`test<Real>()` first checks NaN propagation and absence of unexpected NaNs over sample points. It then compares orders 0 through 5 against explicit formulas, checks float/long-double suffix variants for equality, verifies the Hermite recurrence, checks sign changes around tabulated roots through degree 20, and validates infinity/overflow signs. `main()` runs this over libc++ floating-point type lists and selected integer types.

## Dependencies
The file includes `<array>`, `<cassert>`, `<cmath>`, `<limits>`, `<vector>`, and `type_algorithms.h`. It is unsupported before C++17 and marked `XFAIL: LLVM-LIBC-FIXME` for missing `powl` in LLVM libc.

## Integration Points
This is part of libc++'s `<cmath>` special-functions suite. It uses shared type-list helpers to scale coverage across supported arithmetic types.

## Risks
Floating tolerances are tuned by type and platform. Non-IEC559 systems use lower maximal order due to exponent limits. Root tables and overflow thresholds are hardcoded and must match implementation accuracy expectations.

## Test/Build Signals
Passing indicates numerically plausible Hermite implementation behavior, suffix overload wiring, integer overload forwarding, and correct handling of infinities and NaNs.
