# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/indirect/ctor.cc

## Purpose
Covers feature-test macros, deduction guides, default/forwarding/in-place construction, and allocator-aware construction for `std::indirect`.

## Important APIs/Data Structures
- Key APIs: `std::indirect`.
- Local helper types/aliases: `Obj`, `UneqAlloc`, `UneqVecAlloc`, `ScopedAlloc`, `Alloc`.
- Allocator scaffolding from `testsuite_allocator.h` supplies tracker, unequal, default-init, or propagating allocators so allocation paths can be asserted.

## Control Flow
`main()` drives the scenario by calling `test_deduction_guides()`, `test_default_ctor()`, `test_forwarding_ctor()`, `test_inplace_ctor()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<scoped_allocator>`, `<utility>`, `<vector>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_allocator.h` provides allocator personalities and counters used as behavioral oracles.

## Integration Points
This file integrates with the proposed C++26 `std::indirect` implementation and `testsuite_allocator.h` helpers to validate deep-copy/move semantics, allocator rules, and comparison contracts.

## Risks
Feature-test macro checks are brittle by design: any macro value skew immediately breaks compilation or preprocessing.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 58; `static_assert` count: 3.
- Feature-test/build macros touched: `__cpp_lib_indirect`.
