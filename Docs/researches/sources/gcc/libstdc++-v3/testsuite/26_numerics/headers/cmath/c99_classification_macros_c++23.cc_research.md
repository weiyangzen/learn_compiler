# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/c99_classification_macros_c++23.cc

## Purpose
Header conformance coverage that checks overload visibility, namespace exposure, deprecation state,
linkage, or defect-report behavior for the C/C++ numeric headers under the requested language mode.

## Important APIs/Data Structures
Entry/test functions present: `main`.
Assertion or feature macros used: `__STDCPP_FLOAT16_T__`, `__STDCPP_FLOAT32_T__`,
`__STDCPP_FLOAT64_T__`, `__STDCPP_FLOAT128_T__`, `__STDCPP_BFLOAT16_T__`.
Direct header dependencies declared in the file: `<cmath>`, `<stdfloat>`.

## Control Flow
Runtime flow is minimal: `main` performs the check directly or calls a single focused helper before
returning success.

## Dependencies
Standard headers in play: `<cmath>`, `<stdfloat>`.
DejaGnu directives constrain how the test is consumed: `dg-do link { target c++23`; `dg-excess-
errors "" { target uclibc`.

## Integration Points
Integrates with the libstdc++ testsuite harness as a narrow contract check for the standard-library
facility named by the file path.

## Risks
The main regression risk is accidental broadening or narrowing of the tested overload set, which
this file catches through small but targeted inputs and compile-mode constraints.

## Test/Build Signals
Primary harness mode: link-stage validation.
Build gating and expectations: `dg-do link { target c++23`.
