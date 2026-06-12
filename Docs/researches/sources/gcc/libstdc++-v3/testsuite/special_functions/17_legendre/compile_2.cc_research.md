# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/17_legendre/compile_2.cc

## Purpose
This compile-only test verifies the global C-header Legendre APIs from `<math.h>` in C++ mode.

## Important APIs/Data Structures
- `legendre`, `legendref`, `legendrel`
- `unsigned int l = 2`
- Local sample inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` calls the global-name overloads with one representative order and returns. A successful compile is the expected outcome.

## Dependencies
- `<math.h>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
It complements the `<cmath>` compile check by ensuring the C compatibility surface is also exposed.

## Risks
- Does not test execution or special values.
- Sensitivity is limited to declaration exposure.

## Test/Build Signals
- Expected action: compile successfully.
- Failure indicates a broken global declaration set in `<math.h>`.
