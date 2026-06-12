# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/19_sph_bessel/compile.cc

## Purpose
This compile-only test verifies that spherical Bessel special functions are declared in `<cmath>` and callable with an unsigned order plus floating argument.

## Important APIs/Data Structures
- `std::sph_bessel`, `std::sph_besself`, `std::sph_bessell`
- Local order `unsigned int n = 0`
- Sample scalar inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` initializes one order and three finite arguments, calls the generic and typed APIs, and returns. Successful compilation is the pass condition.

## Dependencies
- `<cmath>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file provides the public-header smoke test that complements the runtime NaN and value checks for spherical Bessel functions.

## Risks
- No numeric verification.
- Order-zero only; declaration issues for other integer widths or constexpr use are not covered.

## Test/Build Signals
- Expected action: compile successfully.
- Failure indicates header declaration or overload-resolution problems.
