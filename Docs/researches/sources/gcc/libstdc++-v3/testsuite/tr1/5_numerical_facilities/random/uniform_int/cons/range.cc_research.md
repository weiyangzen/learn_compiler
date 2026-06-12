# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/uniform_int/cons/range.cc

_Specification anchor in source: 5.1.7.1 class template uniform_int_

## Purpose
This file is a runtime test for the explicit-range `std::tr1::uniform_int<>` constructor. It verifies that user-supplied bounds are preserved by the distribution object.

## Important APIs/Data Structures
- `std::tr1::uniform_int<> u(1, 20)`.
- `min()` and `max()` publication.
- `VERIFY` checks for the stored interval endpoints.

## Control Flow
- `test01` constructs `u` with bounds `1` and `20`.
- It verifies `u.min()` and `u.max()` report those exact values.
- The test ends without generating random samples.

## Dependencies
- Depends on `<tr1/random>` for the TR1 random engine/distribution declarations.
- Uses `testsuite_hooks.h` for the `VERIFY` assertion macro in runtime cases.

## Integration Points
- Connects directly to the `<tr1/random>` API surface that libstdc++ publishes for TR1 consumers.
- Acts as one member of a broader constructor test matrix; comparison, serialization, constants, and predefined-sequence tests live in neighboring files.

## Risks
- Only endpoint storage is tested; range mapping and statistical quality are out of scope.
- Edge cases such as inverted or very large bounds are not exercised here.

## Test/Build Signals
- Build mode inferred from the file body: run-time.
- No explicit `dg-do` directive is present; the file carries a normal `main`-based runtime shape.
