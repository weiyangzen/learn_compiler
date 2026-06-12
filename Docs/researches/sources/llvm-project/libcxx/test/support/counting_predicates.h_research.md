# Research: sources/llvm-project/libcxx/test/support/counting_predicates.h

## Purpose
Wraps predicates so tests can verify how often algorithms invoke unary or binary predicates while preserving predicate results.

## Important APIs/data structures
`unary_counting_predicate<Predicate, Arg>` stores a predicate and mutable `std::size_t` count, exposes legacy `argument_type` and `result_type`, and supports `count` plus `reset`. `binary_counting_predicate<Predicate, Arg1, Arg2>` does the same for two-argument predicates. In C++17 and later, `counting_predicate<Predicate>` stores an external `int*` counter and forwards arbitrary argument packs.

## Control flow
Each call increments the stored or referenced count before invoking the wrapped predicate. Const call operators are provided where needed so algorithms taking predicates by const object still update the mutable count.

## Dependencies
Uses `<cstddef>`, `<utility>`, and `test_macros.h`.

## Integration points
Used by algorithm complexity and behavioral tests to assert exact or bounded predicate invocation counts.

## Risks
`counting_predicate` defaults `count_` to `nullptr`; calling a default-constructed wrapper is invalid. Counters are not atomic and are intended for deterministic single-threaded tests.

## Test/build signals
Correct tests inspect `count()` or the external integer after algorithm execution. Unexpected counts indicate changed complexity, short-circuiting, or predicate forwarding behavior.
