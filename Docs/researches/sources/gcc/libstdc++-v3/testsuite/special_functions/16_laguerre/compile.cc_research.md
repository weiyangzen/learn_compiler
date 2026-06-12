# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/16_laguerre/compile.cc

## Purpose
This compile-only test verifies that the C++ special-function Laguerre APIs are declared in `<cmath>` and accept the expected `(unsigned int, floating)` signature.

## Important APIs/Data Structures
- `std::laguerre`, `std::laguerref`, `std::laguerrel`
- Local degree `unsigned int n = 2`
- Representative inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` initializes one degree and three floating arguments, calls each overload form, and returns. Compilation is the pass condition.

## Dependencies
- `<cmath>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This is the interface smoke test that backs up the runtime Laguerre tests in the same directory.

## Risks
- No runtime or boundary validation.
- Only a single degree is used.

## Test/Build Signals
- Expected action: compile successfully.
- Failure indicates a public header or overload declaration issue.
