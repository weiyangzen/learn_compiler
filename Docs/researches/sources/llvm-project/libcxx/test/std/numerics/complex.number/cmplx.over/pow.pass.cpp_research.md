# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/cmplx.over/pow.pass.cpp

## Purpose
Tests mixed arithmetic overloads of `std::pow` involving scalars and `std::complex` operands, including promotion of integral and floating operands to the expected `std::complex<V>` result type.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- `std::is_same`, `std::enable_if`, or constructibility traits used for compile-time conformance checks
- `std::pow` overload resolution and arithmetic promotion rules
- Source synopsis cues:
  - `<complex>`
  - `template<Arithmetic T, Arithmetic U>`
  - `complex<promote<T, U>::type>`
  - `pow(const T& x, const complex<U>& y);`
  - `template<Arithmetic T, Arithmetic U>`

## Control Flow
- Template helper functions instantiate the same check for multiple element types.
- Compile-time assertions verify exact types, noexcept properties, constexpr evaluation, or trait results.
- Runtime execution is a straight-line `main` with `assert` statements over constructed values and result state.

## Dependencies
- Standard headers: `complex`, `type_traits`, `cassert`.
- Test support headers: `test_macros.h`, `../cases.h`.
- Lit/test-suite directives present: `XFAIL: LLVM-LIBC-FIXME`.
- `../cases.h` supplies complex special-value cases and helpers such as classification/about comparisons.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.
- Marked expected-fail for LLVM libc configurations lacking some long double math support.

## Risks
- `long double` coverage can vary by target ABI and math library completeness.
- Exact type/reference/noexcept expectations can fail even when runtime values look correct.

## Test/Build Signals
- Pass source: it should compile, run, and return `0` with all assertions enabled.
- Runtime `assert` checks: 6; `static_assert` checks: 3.
- Relevant lit directives: `XFAIL: LLVM-LIBC-FIXME`.
