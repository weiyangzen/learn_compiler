# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/20_sph_legendre/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for the spherical Legendre APIs using a representative degree/order pair `l = 2`, `m = 1`.

## Important APIs/Data Structures
- `std::sph_legendre`, `std::sph_legendref`, `std::sph_legendrel`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- Local indices `unsigned int l = 2, m = 1`
- `VERIFY`

## Control Flow
`test01()` creates NaN angle inputs for all three floating types, calls the generic and typed spherical Legendre functions with fixed `(l, m)`, and verifies every result is NaN. `main()` invokes the test.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This is the only listed `20_sph_legendre` file in the work item and therefore the sole requested research artifact for that function family. It provides special-value behavior coverage for the public API.

## Risks
- Only one `(l, m)` pair is sampled.
- The file does not check normalization, angle-domain boundaries, or numeric accuracy for finite inputs.
- Because only NaN input is tested, coupling between degree/order validation and argument handling remains unexamined.

## Test/Build Signals
- Expected action: successful runtime execution with all NaN verifications passing.
- Failure indicates inconsistent NaN handling in at least one spherical Legendre overload path.
