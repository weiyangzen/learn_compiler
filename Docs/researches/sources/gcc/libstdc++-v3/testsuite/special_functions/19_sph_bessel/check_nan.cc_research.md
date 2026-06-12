# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/19_sph_bessel/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for spherical Bessel functions at order `n = 0`.

## Important APIs/Data Structures
- `std::sph_bessel`, `std::sph_besself`, `std::sph_bessell`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- Local order `unsigned int n = 0`
- `VERIFY`

## Control Flow
`test01()` creates NaN inputs for float, double, and long double, evaluates all overload forms, and verifies every result is NaN. `main()` runs the test.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `dg-prune-output ".*warning: tgammal has lower than advertised precision"`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This is the domain-semantics test for `19_sph_bessel`. The prune rule shows awareness that dependent long-double math support may emit precision warnings unrelated to the intended NaN check.

## Risks
- Only `n = 0` is tested.
- The warning-prune directive may hide a toolchain symptom that matters elsewhere, even though it is noise for this specific test.
- No checks for oscillatory accuracy or large-argument behavior.

## Test/Build Signals
- Expected action: runtime success with all NaN checks passing and the known `tgammal` precision warning suppressed from affecting test output.
- Failure indicates incorrect special-value handling in the spherical Bessel implementation path.
