# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/15_hermite/compile_2.cc

## Purpose
This compile-only test checks the `<math.h>` global-name Hermite APIs in C++ mode.

## Important APIs/Data Structures
- `hermite`, `hermitef`, `hermitel`
- `unsigned int n = 5`
- Sample float, double, and long double inputs

## Control Flow
`test01()` initializes the order and arguments, calls the global-name overloads, and returns. Compilation success is the expected outcome.

## Dependencies
- `<math.h>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file complements the `<cmath>` compile test and verifies compatibility for code using the C header instead of the C++ namespace form.

## Risks
- Does not exercise runtime behavior or edge domains.
- The global wrappers may vary by header policy, so the test is partly an ABI/header exposure check.

## Test/Build Signals
- Expected action: compile cleanly.
- Failure signals missing or mismatched global special-function declarations.
