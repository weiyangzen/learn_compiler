# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/polymorphic/ctor_poly.cc

## Purpose
Checks polymorphic construction through base/derived hierarchies, type erasure, and allocator-aware in-place construction of derived types.

## Important APIs/Data Structures
- Key APIs: `std::polymorphic`.
- Local helper types/aliases: `Base`, `ObjDerived`, `VecDerived`, `VecBase`, `UneqAlloc`, `ScopedAlloc`.
- Allocator scaffolding from `testsuite_allocator.h` supplies tracker, unequal, default-init, or propagating allocators so allocation paths can be asserted.

## Control Flow
`main()` drives the scenario by calling `test_default_ctor()`, `test_forwarding_ctor()`, `test_inplace_ctor()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<scoped_allocator>`, `<utility>`, `<vector>`, `<testsuite_hooks.h>`, `<testsuite_allocator.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_allocator.h` provides allocator personalities and counters used as behavioral oracles.

## Integration Points
This file integrates with the C++26 `std::polymorphic` implementation, allocator test scaffolding, and erased-base/derived models to validate value semantics under type erasure.

## Risks
Feature-test macro checks are brittle by design: any macro value skew immediately breaks compilation or preprocessing. The polymorphic tests rely on preserved dynamic type during copy or move; slicing or holder-type mistakes would surface here.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 44; `static_assert` count: 1.
- Feature-test/build macros touched: `__cpp_lib_polymorphic`.
