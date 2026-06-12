# Research: sources/gcc/libstdc++-v3/testsuite/20_util/forward/f_neg.cc

## Purpose
Validates std::forward intentional ill-formed or rejected usage in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on cv-ref propagation and forwarding category rules.

## Important APIs/Data Structures
Primary surface area comes from `utility` and standard entities such as `forward`, `move`, `enable_if`, `is_convertible`. Local data carriers and probe types include `T`, `C`, `U`, `B`, `A`. Local helper routines or test entry points include `C`, `A`, `test`, `B`, `main`.

## Control Flow
`main` drives `test`. Those helpers build local probe types, perform 0 `VERIFY` checks and 0 `static_assert` checks, and finish by returning normally only when the observed library behavior matches the expectation.

## Dependencies
Direct header dependencies are `utility`.

## Integration Points
The test integrates directly with `utility` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It is primarily an interface contract test for template argument deduction and reference preservation, which downstream perfect-forwarding utilities rely on.

## Risks
Diagnostic-based expectations can be brittle because parser wording and instantiation backtraces change more easily than semantics.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 1 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
