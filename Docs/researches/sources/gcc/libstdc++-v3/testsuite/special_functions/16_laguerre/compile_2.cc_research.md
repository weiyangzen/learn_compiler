# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/16_laguerre/compile_2.cc

## Purpose
This file checks that the `<math.h>` global-name Laguerre entry points are available in C++11 mode.

## Important APIs/Data Structures
- `laguerre`, `laguerref`, `laguerrel`
- `unsigned int n = 2`
- Local float, double, and long double sample inputs

## Control Flow
`test01()` calls the global-name functions with one representative degree and returns. Compilation success is the entire test.

## Dependencies
- `<math.h>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
It complements the namespace-qualified compile test and guards the compatibility layer exposed through the C header.

## Risks
- No numeric assertions.
- Not sensitive to runtime linkage or math-environment behavior.

## Test/Build Signals
- Expected action: compile cleanly.
- Failure means the global forms are missing or mismatched.
