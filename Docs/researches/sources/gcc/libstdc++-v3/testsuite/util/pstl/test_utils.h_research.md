# Research: sources/gcc/libstdc++-v3/testsuite/util/pstl/test_utils.h

## Purpose
Supplies the bulk of PSTL testsuite scaffolding: assertions, iterator adapters, synthetic sequences, lifetime-checking helper types, execution-policy/iterator invocation matrices, and allocator/object wrappers used to exercise algorithm requirements.

## Important APIs/Data Structures
- Assertion layer: `EXPECT_TRUE`, `EXPECT_FALSE`, `EXPECT_EQ`, `EXPECT_EQ_N`, `expect`, `expect_equal`, and `issue_error_message`.
- Iterator wrappers: `ForwardIterator`, `BidirectionalIterator`, reverse/const adapters, `MakeIterator`, and `iterator_invoker`.
- Data models: `Sequence<T>`, `MemoryChecker`, `Wrapper<T>`, numeric helper types such as `Number`, `MonoidElement`, `Matrix2x2`, and predicates/adapters used by PSTL tests.
- Dispatch framework: `invoke_on_all_iterator_types`, `invoke_on_all_policies`, `reverse_invoker`, `NonConstAdapter`, and the `run_for_*` tagged wrappers.
- Utility algorithms and fixtures: `fill_data`, `transform_reduce_serial`, `test_algo_basic_single`, `test_algo_basic_double`, and `invoke_if`.

## Control Flow
- Failure handling is immediate: expectation helpers format an error message and call `std::exit(EXIT_FAILURE)`.
- Many PSTL tests build `Sequence` instances, then use `invoke_on_all_policies` to run the same functor under `seq`, `unseq`, `par`, and `par_unseq`.
- `invoke_on_all_iterator_types` expands each policy invocation over random-access, forward, bidirectional, and reverse iterator adapters where valid.
- Lifetime-sensitive tests use `MemoryChecker` and `Wrapper<T>` to detect invalid construction, destruction, and move behavior through counters and state tags.

## Dependencies
- Standard headers for atomics, iterators, smart pointers, and streams.
- `pstl_test_config.h` for environment-specific suppression macros.
- Execution policies and PSTL internals are referenced indirectly in templates and `invoke_if`.

## Integration Points
- This header is the central reusable utility layer for PSTL algorithm tests.
- Test functors are expected to be compatible with the policy/iterator invocation signatures defined here.
- The design explicitly avoids including `<algorithm>` so accidental header dependencies in PSTL code remain detectable.

## Risks
- The file defines non-inline objects such as `MemoryChecker::alive_object_counter` and `Wrapper<T>` static members in the header, which can rely on template instantiation rules and ODR discipline.
- `issue_error_message` exits the process, so one failure stops the entire current binary rather than accumulating test results.
- The dispatch matrix is complex; subtle iterator-category or reverse-iterator mistakes can change which cases are actually exercised.

## Test/Build Signals
- This file is pure test infrastructure; its success signal is that downstream PSTL tests compile and exercise many policy/iterator combinations.
- Numerous compile-time SFINAE branches intentionally reject unsupported iterator patterns, so build coverage matters as much as runtime coverage.
- Runtime diagnostics are explicit and include source location and context string, making failures actionable when a test using this header trips an expectation.
