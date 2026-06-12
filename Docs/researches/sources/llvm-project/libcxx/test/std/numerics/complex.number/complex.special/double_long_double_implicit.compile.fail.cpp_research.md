# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/complex.special/double_long_double_implicit.compile.fail.cpp

## Purpose
Negative conformance test ensuring narrowing or otherwise explicit `std::complex` specialization conversions are not accepted by copy-initialization.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- Source synopsis cues:
  - `<complex>`
  - `template<> class complex<double>`
  - `explicit constexpr complex(const complex<long double>&);`

## Control Flow
- The file is expected to fail compilation or verification rather than produce a passing executable.

## Dependencies
- Standard headers: `complex`, `cassert`.
- No local quoted test support header is included.
- No source-local lit directive is present.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.
- Relies on compile-fail test handling; a successful compilation is a regression.

## Risks
- `long double` coverage can vary by target ABI and math library completeness.
- Negative tests must remain invalid for the specific reason under test; unrelated diagnostics can hide a real regression.
- The same operation must satisfy both runtime and constant-evaluation constraints in newer standards modes.

## Test/Build Signals
- Compile-fail source: the expected signal is rejection by the libc++ test runner.
- Runtime `assert` checks: 2; `static_assert` checks: 0.
