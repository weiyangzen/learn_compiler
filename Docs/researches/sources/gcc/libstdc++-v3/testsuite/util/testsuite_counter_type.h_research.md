# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_counter_type.h

## Purpose
Defines a small instrumented value type that counts constructor, assignment, comparison, move, and destruction operations. Tests use it to verify object lifetime and algorithm/container copy-move behavior.

## Important APIs/data structures
- `__gnu_test::counter_type` with static counters:
  `default_count`, `specialize_count`, `copy_count`, `copy_assign_count`,
  `less_compare_count`, optional `move_count`, `move_assign_count`,
  `destructor_count`.
- `counter_type::reset()` to zero all counters.
- Comparison operators `operator==` and `operator<`.
- `counter_type_hasher` for unordered-container tests.

## Control flow
- Every constructor, assignment operator, comparison, and destructor increments its corresponding static counter.
- C++11 move constructor and move assignment are conditionally available and tracked separately.
- `reset()` must be called by tests to establish a clean baseline before an operation sequence.

## Dependencies
- Uses `std::size_t` in the hasher but does not include `<cstddef>` explicitly; it relies on surrounding includes in consumers or transitive headers.

## Integration points
- Useful in container tests, algorithm tests, and unordered container tests that need both ordering and hashing.
- Static data members are defined in the header, so each translation unit gets the instrumentation directly.

## Risks
- Header-defined non-inline static data members can be problematic in multi-translation-unit contexts unless each use is isolated the way the testsuite expects.
- Not thread-safe; concurrent operations on counters race.
- Counts only the operations explicitly instrumented, not allocator activity or hidden moves elided by the compiler.

## Test/build signals
- Behavior differs across pre-C++11 and C++11+ builds because move counters only exist in newer language modes.
- Runtime-only instrumentation; failures typically show as unexpected counter values in tests.
