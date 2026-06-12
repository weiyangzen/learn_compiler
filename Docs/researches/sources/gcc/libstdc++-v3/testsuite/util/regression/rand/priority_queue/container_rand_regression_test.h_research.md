# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/rand/priority_queue/container_rand_regression_test.h

## Purpose
Declares the random-regression harness for a specific priority-queue container, covering randomized push/modify/pop/erase/clear/split-join behavior, API-shape checks, and comparison against a native priority-queue model.

## Important APIs/Data Structures
- `container_rand_regression_test<Cntnr>` stores test probabilities, the random generator, tested container pointer, native priority queue, allocator, and current iteration state.
- The operation enum is `insert_op`, `modify_op`, `erase_op`, `clear_op`, `other_op`.
- `test_traits` is `regression_test_traits<cntnr>` from the priority-queue trait layer.
- Method declarations cover container definition checks, iterator/policy access, constructors, push/modify/pop/erase variants, split/join, comparison, and debug printing.
- `destructor_printer` mirrors the associative harness by dumping deferred error context if an exception escapes.

## Control Flow
- This header declares the public and private harness interface and includes the unlisted `.tcc` implementation at the end.
- The visible macro structure (`PB_DS_RUN_MTHD`, `PB_DS_COND_COMPARE`, `_GLIBCXX_THROW_IF_`) indicates the implementation retries operations across exception-injection scenarios and conditionally compares tested/native states.
- Random operation selection is delegated to `get_next_op` and `get_next_sub_op`.

## Dependencies
- PBDS priority queue support, testsuite RNG, XML formatter, priority-queue string formatting, and priority-queue regression traits.
- `regression/basic_type.hpp` supplies the synthetic value type.
- The native reference type is `native_priority_queue<std::string, true>`.

## Integration Points
- Consumed by `rand_regression_test.hpp` for priority queues.
- Bridges PBDS container behavior to a simplified native model through `regression_test_traits`.
- Like the associative harness, it is split between declaration and a `.tcc` implementation outside the allowed source set.

## Risks
- Exact randomized control flow is not visible because the substantive implementation is in the unlisted `.tcc`.
- The `_GLIBCXX_THROW_IF_` macro prints extensive diagnostics and assumes both tested and native containers are printable.
- Capability coverage is broad and container-category-sensitive, so template breakage can be difficult to localize.

## Test/Build Signals
- Compilation verifies that the target queue supports the required randomized test surface.
- Runtime failures are expected to include detailed diagnostic dumps before throwing.
- The included `.tcc` makes this header the entry point for template instantiation and thus a focal point for build errors.
