# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/09_cyl_bessel_k/compile_2.cc

## Purpose
This compile-only companion test checks the `<math.h>` global-name forms of the cylindrical Bessel K API.

## Important APIs and Data Structures
- Global `cyl_bessel_k`, `cyl_bessel_kf`, and `cyl_bessel_kl`.
- Plain floating-point locals only.

## Control Flow
`test01()` creates representative arguments and calls each global function. Compilation success is the only acceptance criterion.

## Dependencies
- `<math.h>`.
- C++11 compile-only DejaGNU directives.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
The file checks the compatibility layer that exposes the special functions outside `namespace std`. It complements the `<cmath>` compile test and helps guard header regressions affecting C-style include users.

## Risks
- It does not verify runtime linkage or behavior.
- Header policy changes around global-name exposure can break the test even if the math implementation remains correct.

## Test/Build Signals
- The distinguishing build signal is the use of unqualified function names from `<math.h>`.
- `dg-do compile` keeps this cheap enough to run as a broad API smoke test.

