# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/cmplx.over/conj.pass.cpp

## Purpose
Tests the arithmetic overload of `std::conj` for non-complex arithmetic inputs and verifies it produces the promoted result expected by the complex number overload set.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- `std::is_same`, `std::enable_if`, or constructibility traits used for compile-time conformance checks
- `std::conj` overload resolution and arithmetic promotion rules
- Source synopsis cues:
  - `<complex>`
  - `template<class T>      complex<T>           conj(const complex<T>&); // constexpr in C++20`
  - `complex<long double> conj(long double);       // constexpr in C++20`
  - `complex<double>      conj(double);            // constexpr in C++20`
  - `template<Integral T>   complex<double>      conj(T);                 // constexpr in C++20`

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
- `test_macros.h` controls dialect-sensitive constexpr/static-assert coverage.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.

## Risks
- `long double` coverage can vary by target ABI and math library completeness.
- Exact type/reference/noexcept expectations can fail even when runtime values look correct.
- The same operation must satisfy both runtime and constant-evaluation constraints in newer standards modes.

## Test/Build Signals
- Pass source: it should compile, run, and return `0` with all assertions enabled.
- Runtime `assert` checks: 12; `static_assert` checks: 9.
- Some checks are conditional on `TEST_STD_VER`, so coverage changes by standard mode.
