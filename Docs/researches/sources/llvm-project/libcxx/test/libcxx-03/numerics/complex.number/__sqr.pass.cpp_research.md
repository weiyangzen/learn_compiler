# Research: sources/llvm-project/libcxx/test/libcxx-03/numerics/complex.number/__sqr.pass.cpp

## Purpose
This file checks libc++ internal complex-number `__sqr` helper for representative complex inputs and arithmetic types. It belongs to the numeric library internals portion of the requested subset.

Source intent cues:
- <complex>
- template<class T>
- complex<T>
- __sqr(const complex<T>& x);

## Important APIs/Data Structures
- standard API references: `std::is_same`, `std::complex`, `std::__sqr`, `std::abs`, `std::isnan`, `std::isinf`.
- libc++ internal names: `__sqr`.
- local functions/helpers: `test`, `for`, `assert`, `main`.

Observed includes:
- `complex`
- `cassert`
- `test_macros.h`

## Control Flow
Runtime control enters `main`, then local helper functions such as `test`, `for`, `assert`, `main` build representative values and rely on assertions/static assertions to pin the expected behavior.

## Dependencies
Included headers/local helpers: `complex`, `cassert`, `test_macros.h`.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with the libc++ lit suite for numeric library internals; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- the test touches libc++ private implementation names, so internal refactors require coordinated updates.

## Test/Build Signals
This is a runtime pass test: success means the executable returns normally and all assertions hold. Assertion/static assertion count observed in the source: `12`.

Lit/source directives:
- No file-local lit directives.
