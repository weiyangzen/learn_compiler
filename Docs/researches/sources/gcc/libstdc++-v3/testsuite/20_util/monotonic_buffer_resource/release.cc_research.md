# Research: sources/gcc/libstdc++-v3/testsuite/20_util/monotonic_buffer_resource/release.cc

## Purpose
This runtime test exercises `monotonic_buffer_resource::release`, checking bulk reclamation, upstream resource stability, next-buffer-size reset, reuse of the initial buffer, and LWG 3120 behavior. Source-side regression markers include `test05() // LWG 3120`.

## Important APIs/data structures
Primary library surface: `std::size_t`, `std::pmr::monotonic_buffer_resource`, `std::pmr::null_memory_resource`. Local scaffolding types: `resource`. Named helper/test functions: `do_deallocate`, `test01`, `test02`, `test03`, `test04`, `test05`, `main`. Assertion machinery: `VERIFY`. Headers in play: `<memory_resource>`, `<testsuite_allocator.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as `test01`, `test02`, `test03`, `test04`, `test05`. There are 22 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes. `release()` acts as a phase boundary in the PMR tests: allocations happen first, then the resource is reset, and finally the test reuses the object to confirm state reset.

## Dependencies
The direct header dependencies are `<memory_resource>`, `<testsuite_allocator.h>`. `<testsuite_allocator.h>` contributes custom PMR-aware helper resources such as `__gnu_test::memory_resource` and default-resource guards. The PMR tests also depend on process-wide default resource state and the semantics of the upstream `memory_resource` ecosystem.

## Integration points
These files validate the public PMR interface against the libstdc++ testsuite's synthetic memory resources, which means allocator hooks, equality dispatch, and global default-resource state all participate.

## Risks
The PMR tests are sensitive to allocator bookkeeping, alignment, and lifetime rules; regressions can surface as leaks, wrong equality semantics, or exceptions thrown from the wrong layer.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++17 } }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold.
