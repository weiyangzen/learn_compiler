# Research: sources/llvm-project/libcxx/test/support/container_debug_tests.h

## Purpose
Defines generic debug-mode container tests that verify libc++ iterator hardening detects invalid iterator operations, wrong-container erase, invalidated iterators, and allocator-incompatible swaps.

## Important APIs/data structures
`IteratorDebugChecks::ContainerType` classifies supported containers. Helper predicates identify sequential, associative, unordered, set, map, and multi containers. `ContainerDebugHelper` manufactures values for scalar and map-like value types. `BasicContainerChecks<Container, CT, Helper>` is the main runner with `run`, `run_iterator_tests`, `run_container_tests`, `run_allocator_aware_tests`, `makeContainer`, and per-scenario private checks.

## Control flow
`run` sequences iterator, container, and allocator-aware tests. It creates small containers, performs valid operations first, then wraps invalid operations in `EXPECT_DEATH`. `if constexpr` disables checks that are not applicable to `forward_list`, `vector<bool>`, or string-specific swap behavior.

## Dependencies
Requires libc++, debug hardening mode, and C++17. Uses `check_assertion.h`, `test_allocator.h`, assertions, and standard container primitives.

## Integration points
Individual container debug tests instantiate `BasicContainerChecks` with a container using `test_allocator<value_type>` and the proper `ContainerType`.

## Risks
The file is intentionally libc++-specific and rejects other libraries or non-debug hardening builds. It depends on death-test behavior and exact debug assertion semantics.

## Test/build signals
Preprocessor errors identify unsupported build modes. Runtime success means all expected invalid operations die while valid setup operations continue.
