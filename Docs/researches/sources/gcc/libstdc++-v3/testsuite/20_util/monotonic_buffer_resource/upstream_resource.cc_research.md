# Research: sources/gcc/libstdc++-v3/testsuite/20_util/monotonic_buffer_resource/upstream_resource.cc

## Purpose
This runtime test checks that `monotonic_buffer_resource` captures its upstream resource at construction time and does not follow later changes to the process-wide default resource.

## Important APIs/data structures
Primary library surface: `std::pmr::null_memory_resource`, `std::pmr::new_delete_resource`, `std::pmr::set_default_resource`, `std::pmr::monotonic_buffer_resource`. Named helper/test functions: `test01`, `main`. Assertion machinery: `VERIFY`. Headers in play: `<memory_resource>`, `<testsuite_allocator.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as `test01`. There are 12 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes.

## Dependencies
The direct header dependencies are `<memory_resource>`, `<testsuite_allocator.h>`. `<testsuite_allocator.h>` contributes custom PMR-aware helper resources such as `__gnu_test::memory_resource` and default-resource guards. The PMR tests also depend on process-wide default resource state and the semantics of the upstream `memory_resource` ecosystem.

## Integration points
These files validate the public PMR interface against the libstdc++ testsuite's synthetic memory resources, which means allocator hooks, equality dispatch, and global default-resource state all participate.

## Risks
The PMR tests are sensitive to allocator bookkeeping, alignment, and lifetime rules; regressions can surface as leaks, wrong equality semantics, or exceptions thrown from the wrong layer.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++17 } }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold.
