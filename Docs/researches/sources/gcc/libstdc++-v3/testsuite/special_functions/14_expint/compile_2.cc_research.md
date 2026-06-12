# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/14_expint/compile_2.cc

## Purpose
This compile-only test checks the global C-header entry points `expint`, `expintf`, and `expintl` from `<math.h>` in C++11 mode.

## Important APIs/Data Structures
- `expint`, `expintf`, `expintl`
- Simple scalar test inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` initializes one input value per floating type, calls the global functions, and returns. Compilation is the only success criterion.

## Dependencies
- `<math.h>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
The file complements the `<cmath>` namespace check and confirms libstdc++ keeps the C-style spellings available for consumers using `<math.h>`.

## Risks
- No runtime verification.
- Does not check namespace conflicts or argument promotion corner cases.

## Test/Build Signals
- Expected action: compile successfully.
- Failure points to broken global declarations or header integration.
