# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/indirect/move.cc

## Purpose
Checks move construction, move assignment, swap, valueless propagation, and constexpr behavior for `std::indirect` without spurious allocations.

## Important APIs/Data Structures
- Key APIs: `std::indirect`.
- Local helper types/aliases: `Counter`, `Vector`, `Indirect`, `Alloc`.
- Allocator scaffolding from `testsuite_allocator.h` supplies tracker, unequal, default-init, or propagating allocators so allocation paths can be asserted.

## Control Flow
`main()` drives the scenario by calling `verifyNoAllocations()`, `test_ctor()`, `test_assign()`, `test_swap()`, `test_valueless()`, `test_constexpr()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<scoped_allocator>`, `<utility>`, `<vector>`, `<optional>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_allocator.h` provides allocator personalities and counters used as behavioral oracles.

## Integration Points
This file integrates with the proposed C++26 `std::indirect` implementation and `testsuite_allocator.h` helpers to validate deep-copy/move semantics, allocator rules, and comparison contracts.

## Risks
The behavior depends on preserving precise moved-from and valueless states, which are easy to regress when storage or allocator internals change. Allocation-count assertions assume stable allocation paths; small storage-management refactors can require updating the expected counters.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 40; `static_assert` count: 1.
