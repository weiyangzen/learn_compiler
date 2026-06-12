# Research: sources/gcc/libstdc++-v3/include/ext/throw_allocator.h

## Purpose
This GNU extension provides fault-injection types for exception-safety testing. It includes throwing value types, throwing allocators, allocation/construction annotation logs, and deterministic or probabilistic throw conditions.

## Important APIs/data structures
- Exception type `forced_error` and helper `__throw_forced_error`.
- `annotate_base` tracks allocated and, in C++11+, constructed addresses with labels.
- Throw conditions: `limit_condition` and `random_condition`, each with scope adjustors.
- Value wrappers: `throw_value_base`, `throw_value_limit`, `throw_value_random`.
- Allocators: `throw_allocator_base`, `throw_allocator_limit`, `throw_allocator_random`.
- `std::hash` specializations for the throwing value types in C++11+.

## Control flow
Condition policies decide when to throw. `limit_condition` increments a counter and throws at a configured call count; `random_condition` samples a PRNG against a configured probability. The value wrappers call `throw_conditionally()` from constructors, assignment, arithmetic, comparison, and increment. The allocator wrapper calls it before allocation, then logs allocations and constructions so later checks can detect leaks, double insertion, size mismatches, or missing destruction.

## Dependencies
This header depends on standard containers, random utilities, strings, streams, exception helpers, and allocator traits. It is a testing utility rather than a production allocator.

## Integration points
Containers and algorithms can be instantiated with `throw_value_*` and `throw_allocator_*` to probe strong/basic exception guarantees. Test code can tune limits or probabilities, set labels, and then query `annotate_base::check` to verify cleanup behavior after failures.

## Risks
The API intentionally injects failures, so accidental use in non-test code would be disruptive. `random_condition` can make failures non-reproducible unless seeded explicitly. The annotation maps are process-global statics, which is convenient for tests but unfriendly to parallelism and cross-test isolation.

## Test/build signals
This file is itself a test aid, so the most important signals are real exception-safety harnesses: labeled allocation scopes, forced throws at specific operation counts, leak detection after unwinding, and hash/comparison behavior under injected exceptions. The C++11 branches also need dedicated coverage because they add construction tracking and hash specializations.
