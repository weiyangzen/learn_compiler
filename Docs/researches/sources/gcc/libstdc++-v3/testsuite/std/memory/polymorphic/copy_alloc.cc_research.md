# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/polymorphic/copy_alloc.cc

## Purpose
Verifies copy semantics of `std::polymorphic` under scoped and propagating allocators, including allocator personality transfer.

## Important APIs/Data Structures
- Key APIs: `std::polymorphic`.
- Local helper types/aliases: `Base`, `VecDerived`, `VecBase`, `Counter`, `PropAlloc`, `Vector`, `ScopedAlloc`, `Polymorphic`.
- Allocator scaffolding from `testsuite_allocator.h` supplies tracker, unequal, default-init, or propagating allocators so allocation paths can be asserted.

## Control Flow
`main()` drives the scenario by calling `test_ctor()`, `test_assign()`, `test_valueless()`, `test_all()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<scoped_allocator>`, `<utility>`, `<vector>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_allocator.h` provides allocator personalities and counters used as behavioral oracles.

## Integration Points
This file integrates with the C++26 `std::polymorphic` implementation, allocator test scaffolding, and erased-base/derived models to validate value semantics under type erasure.

## Risks
The behavior depends on preserving precise moved-from and valueless states, which are easy to regress when storage or allocator internals change. Allocation-count assertions assume stable allocation paths; small storage-management refactors can require updating the expected counters.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 83; `static_assert` count: 0.
