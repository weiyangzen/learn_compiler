# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/complex.tuple/get.verify.cpp

## Purpose
Negative verification test for tuple-like `std::complex` support, checking that invalid tuple protocol usage produces the expected diagnostics.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- `std::get`, `std::tuple_size`, and `std::tuple_element` customizations for `std::complex`
- Source synopsis cues:
  - `<complex>`
  - `template<size_t I, class T>`
  - `constexpr T& get(complex<T>&) noexcept;`
  - `template<size_t I, class T>`
  - `constexpr T&& get(complex<T>&&) noexcept;`

## Control Flow
- Template helper functions instantiate the same check for multiple element types.
- `main` runs the helper for `float`, `double`, and `long double` where applicable.
- The file is expected to fail compilation or verification rather than produce a passing executable.

## Dependencies
- Standard headers: `cassert`, `complex`, `utility`.
- No local quoted test support header is included.
- Lit/test-suite directives present: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23`.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.
- Relies on verifier diagnostics embedded in comments; expected-error annotations are part of the integration contract.
- Dialect gating keeps the test out of standards modes that do not provide the required language/library feature.

## Risks
- `long double` coverage can vary by target ABI and math library completeness.
- Negative tests must remain invalid for the specific reason under test; unrelated diagnostics can hide a real regression.
- The same operation must satisfy both runtime and constant-evaluation constraints in newer standards modes.

## Test/Build Signals
- Verifier source: expected diagnostics are encoded in the file; detected expected-diagnostic markers: 4.
- Runtime `assert` checks: 0; `static_assert` checks: 0.
- Relevant lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23`.
