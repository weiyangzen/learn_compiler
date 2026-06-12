# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/03_beta/compile.cc

## Purpose
This compile-only test ensures the `<cmath>` beta overloads are declared and callable.

## Important APIs/Data Structures
- `std::beta`
- `std::betaf`
- `std::betal`
- Local sample inputs for `float`, `double`, and `long double`

## Control Flow
- `test01()` initializes two arguments for each precision and calls the overload set.
- There is no runtime checking.

## Dependencies
- `<cmath>`
- The special-functions macro defined by the DejaGNU options

## Integration Points
- It validates the namespace `std` API surface independently of the runtime reference tests.

## Risks
- No semantic or numeric coverage.
- Discarded return values mean the test only proves overload lookup and declaration presence.

## Test/Build Signals
- `dg-do compile`
- C++11 plus `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`
