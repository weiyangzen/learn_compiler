# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/layout.pass.cpp

## Purpose
Validates `std::complex` object layout assumptions required by the standard and libc++ ABI, including compatibility with adjacent real/imaginary scalar storage.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- Source synopsis cues:
  - `<complex>`

## Control Flow
- Template helper functions instantiate the same check for multiple element types.
- `main` runs the helper for `float`, `double`, and `long double` where applicable.
- Runtime execution is a straight-line `main` with `assert` statements over constructed values and result state.

## Dependencies
- Standard headers: `complex`, `cassert`.
- Test support headers: `test_macros.h`.
- No source-local lit directive is present.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.

## Risks
- `long double` coverage can vary by target ABI and math library completeness.

## Test/Build Signals
- Pass source: it should compile, run, and return `0` with all assertions enabled.
- Runtime `assert` checks: 6; `static_assert` checks: 0.
