# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/complex.literals/literals1.compile.fail.cpp

## Purpose
Negative conformance test for complex user-defined literals: it intentionally uses a literal suffix outside the enabled literal namespace so overload resolution must fail.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- `std::literals::complex_literals` suffixes `i`, `if`, and `il`

## Control Flow
- The file is expected to fail compilation or verification rather than produce a passing executable.

## Dependencies
- Standard headers: `complex`, `cassert`.
- Test support headers: `test_macros.h`.
- Lit/test-suite directives present: `UNSUPPORTED: c++03, c++11`.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.
- Relies on compile-fail test handling; a successful compilation is a regression.
- Dialect gating keeps the test out of standards modes that do not provide the required language/library feature.

## Risks
- Negative tests must remain invalid for the specific reason under test; unrelated diagnostics can hide a real regression.

## Test/Build Signals
- Compile-fail source: the expected signal is rejection by the libc++ test runner.
- Runtime `assert` checks: 0; `static_assert` checks: 0.
- Relevant lit directives: `UNSUPPORTED: c++03, c++11`.
