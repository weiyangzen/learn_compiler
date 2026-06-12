# Research: sources/gcc/libstdc++-v3/testsuite/20_util/time_point/requirements/duration_neg.cc

## Purpose
Negative compile test ensuring `std::chrono::time_point` rejects duration-like types that are not actual `std::chrono::duration` specializations.

## Important APIs/data structures
- Custom type `durayshun` derived from `chrono::seconds`.
- `std::chrono::time_point<chrono::system_clock, durayshun>`.
- DejaGnu `dg-error` expectations.

## Control flow
- Defines `durayshun` as a derived class that looks duration-like.
- Attempts to instantiate `time_point` with that type as the duration parameter.
- The declaration is annotated to expect a compile error, with an additional expected message about specialization of `std::chrono::duration`.

## Dependencies
- Public header: `<chrono>`.
- DejaGnu compile-fail infrastructure.

## Integration points
- Guards a template constraint in the chrono type system, complementing the positive constructor and requirement tests.
- Helps prevent accidental weakening of `time_point`’s duration-type checks.

## Risks
- Diagnostic wording is partially implementation-defined, so the secondary message pattern may need maintenance.
- It tests one invalid pattern only; other near-duration impostors are not covered.

## Test/build signals
- `// { dg-do compile { target c++11 } }`.
- Passing means compilation fails at the annotated declaration with the expected diagnostic pattern.
