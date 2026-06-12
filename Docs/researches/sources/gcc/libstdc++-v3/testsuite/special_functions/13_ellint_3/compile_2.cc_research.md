# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/13_ellint_3/compile_2.cc

## Purpose
This is the C-header companion to `compile.cc`. It checks that the global-name forms `ellint_3`, `ellint_3f`, and `ellint_3l` are usable from `<math.h>` in C++11 when the special-function macro is enabled.

## Important APIs/Data Structures
- `ellint_3`, `ellint_3f`, `ellint_3l` in the global namespace
- `atan2` from `<math.h>`
- Only local scalar arguments are used

## Control Flow
`test01()` builds float, double, and long double inputs, calls the global overload set, and returns. Compilation is the pass condition.

## Dependencies
- `<math.h>`
- DejaGNU compile directive for `c++11`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file verifies that libstdc++ exposes the C-style names expected by consumers including the C header in C++ mode. It complements the `<cmath>` namespace test in the same directory.

## Risks
- It does not prove runtime behavior.
- Availability of global wrappers can be configuration-sensitive, so failures may reflect header policy rather than the implementation body.
- The test covers normal argument types only, not mixed-type conversions or constant-expression use.

## Test/Build Signals
- Expected action: compile successfully.
- A failure points to broken declarations or missing global wrappers in `<math.h>`.
