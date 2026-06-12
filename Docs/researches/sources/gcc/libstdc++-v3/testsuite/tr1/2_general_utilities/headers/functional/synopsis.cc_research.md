# Research: sources/gcc/libstdc++-v3/testsuite/tr1/2_general_utilities/headers/functional/synopsis.cc

## Purpose
This compile-only libstdc++ testsuite file targets TR1 `<functional>` synopsis declarations. The file acts as a synopsis audit, forward-declaring or naming the interface pieces that the header must export.

## Important APIs/Data Structures
- Primary surface used here: `std::tr1::function`, `std::tr1::bad_function_call`.
- Local scaffolding includes `T`, `reference_wrapper`.
- Assertion style: 0 `static_assert` check(s), 0 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- There is no meaningful runtime path; the compiler is the test harness for this file.
- Coverage comes from declarations, template instantiations, or intentionally ill-formed statements that must be accepted or rejected at compile time.

## Dependencies
- Headers: `<tr1/functional>`.
- DejaGNU/build directives: `{ dg-do compile }`.

## Integration Points

## Risks
- Synopsis coverage proves interface visibility, not semantics; an implementation can still regress while this file keeps compiling.

## Test/Build Signals
- Mode: `compile-only`.
