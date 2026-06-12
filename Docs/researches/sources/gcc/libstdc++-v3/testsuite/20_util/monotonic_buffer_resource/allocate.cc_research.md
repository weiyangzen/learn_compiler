# Research: sources/gcc/libstdc++-v3/testsuite/20_util/monotonic_buffer_resource/allocate.cc

## Purpose
This runtime test exercises allocation behavior for `std::pmr::monotonic_buffer_resource` across all constructor forms, zero-sized allocations, null upstream failure paths, alignment, geometric growth, and exception propagation from custom upstream resources.

## Important APIs/data structures
Primary library surface: `std::pmr::monotonic_buffer_resource`, `std::pmr::null_memory_resource`, `std::bad_alloc`, `std::size_t`, `std::uintptr_t`, `std::numeric_limits`. Local scaffolding types: `resource`, `very_bad_alloc`, `careful_resource`. Named helper/test functions: `test01`, `test02`, `test03`, `test04`, `test05`, `test06`, `test07`, `main`. Assertion machinery: `VERIFY`. Headers in play: `<memory_resource>`, `<testsuite_allocator.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as `test01`, `test02`, `test03`, `test04`, `test05`, `test06`, and 1 more. There are 36 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes. The source contains 3 `try` block(s), so exception propagation and post-failure object state are part of the control-flow contract.

## Dependencies
The direct header dependencies are `<memory_resource>`, `<testsuite_allocator.h>`. `<testsuite_allocator.h>` contributes custom PMR-aware helper resources such as `__gnu_test::memory_resource` and default-resource guards. The PMR tests also depend on process-wide default resource state and the semantics of the upstream `memory_resource` ecosystem.

## Integration points
These files validate the public PMR interface against the libstdc++ testsuite's synthetic memory resources, which means allocator hooks, equality dispatch, and global default-resource state all participate.

## Risks
The PMR tests are sensitive to allocator bookkeeping, alignment, and lifetime rules; regressions can surface as leaks, wrong equality semantics, or exceptions thrown from the wrong layer. Exception-safety is explicitly under test here, so a library change that preserves successful cases but mutates the object on failure would still be a real regression.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++17 } }`, `// { dg-require-cstdint "" }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold.
