# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/17_legendre/compile.cc

## Purpose
This compile-only test checks that `std::legendre` and its typed variants are available from `<cmath>` with the expected signatures.

## Important APIs/Data Structures
- `std::legendre`, `std::legendref`, `std::legendrel`
- Local order `unsigned int l = 2`
- Sample finite inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` initializes the order and arguments, calls each API variant, and returns. Compilation itself is the validation step.

## Dependencies
- `<cmath>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file provides the public-header smoke test that supports the richer runtime tests in the same directory.

## Risks
- No semantic validation.
- Uses only one order and one argument per type.

## Test/Build Signals
- Expected action: successful compilation.
- Failure points to missing declarations or bad overload signatures.
