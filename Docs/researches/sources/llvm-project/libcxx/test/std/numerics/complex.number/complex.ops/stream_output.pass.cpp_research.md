# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/complex.ops/stream_output.pass.cpp

## Purpose
Validates formatted stream insertion for `std::complex`, including accepted grammar, emitted text, and stream state behavior.

## Important APIs/Data Structures
- `std::complex<T>` real/imaginary component storage and comparisons
- `std::istringstream`/`std::ostringstream` stream state and formatting APIs
- Source synopsis cues:
  - `<complex>`
  - `template<class T, class charT, class traits>`
  - `operator<<(basic_ostream<charT, traits>& o, const complex<T>& x);`

## Control Flow
- Runtime execution is a straight-line `main` with `assert` statements over constructed values and result state.

## Dependencies
- Standard headers: `complex`, `sstream`, `cassert`.
- Test support headers: `test_macros.h`.
- Lit/test-suite directives present: `UNSUPPORTED: no-localization`.

## Integration Points
- Integrated as a libc++ standard conformance test under the numerics test tree.
- Protects the `<complex>` implementation surface shared by arithmetic overloads, constructors, tuple protocol, stream operators, and mathematical functions.
- Skipped when localization support is unavailable because stream formatting/parsing depends on localized iostream machinery.

## Risks
- Whitespace, punctuation recovery, EOF/failbit handling, and locale availability are easy regression points for stream operators.

## Test/Build Signals
- Pass source: it should compile, run, and return `0` with all assertions enabled.
- Runtime `assert` checks: 19; `static_assert` checks: 0.
- Relevant lit directives: `UNSUPPORTED: no-localization`.
