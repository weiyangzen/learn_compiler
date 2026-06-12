# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/cmplx.over/proj.pass.cpp

## Purpose
Tests the arithmetic overload of `std::proj` for non-complex arithmetic inputs and verifies it produces the promoted result expected by the complex number overload set.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- `std::is_same`, `std::enable_if`, or constructibility traits used for compile-time conformance checks
- `std::proj` overload resolution and arithmetic promotion rules
- Source synopsis cues:
  - `<complex>`
  - `template<class T>    complex<T>           proj(const complex<T>&);`
  - `complex<long double> proj(long double);`
  - `complex<double>      proj(double);`
  - `template<Integral T> complex<double>      proj(T);`

## Control Flow
- Template helper functions instantiate the same check for multiple element types.
- `main` runs the helper for `float`, `double`, and `long double` where applicable.
- Compile-time assertions verify exact types, noexcept properties, constexpr evaluation, or trait results.
- Runtime execution is a straight-line `main` with `assert` statements over constructed values and result state.

## Dependencies
- Standard headers: `complex`, `type_traits`, `cassert`.
- Test support headers: `test_macros.h`, `../cases.h`.
- No source-local lit directive is present.
- `../cases.h` supplies complex special-value cases and helpers such as classification/about comparisons.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.

## Risks
- `long double` coverage can vary by target ABI and math library completeness.
- Exact type/reference/noexcept expectations can fail even when runtime values look correct.

## Test/Build Signals
- Pass source: it should compile, run, and return `0` with all assertions enabled.
- Runtime `assert` checks: 6; `static_assert` checks: 3.
