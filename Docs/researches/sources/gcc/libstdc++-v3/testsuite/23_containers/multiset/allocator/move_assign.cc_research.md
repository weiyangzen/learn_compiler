# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multiset/allocator/move_assign.cc

## Purpose
This file is a runtime libstdc++ testsuite case that exercises std::multiset. The test focuses on move. Its active language mode is guarded for c++11.

## Important APIs/Data Structures
The central data structure is `std::multiset` and the test usually reduces behavior to either compile-time properties or a small sequence of inserts/erases/moves. Notable local helper types or aliases include `T`, `Cmp`, `__gnu_test`, `propagating_allocator`, `std`, `namespace`. Important exercised APIs include runtime checks via `VERIFY` from `<testsuite_hooks.h>`; `count` lookup coverage for duplicate-key containers; allocator propagation and allocator-aware construction coverage. Iterator surface area matters here, either through ordering checks, const-iterator requirements, or debug safe-iterator validity tracking. Allocator state is part of the contract in this file, so allocator equality/propagation/noexcept rules influence the expected result.

## Control Flow
Runtime control flow is organized around helper functions such as `test01`, `test02`, `test03`, `main`, with `main` dispatching the scenario sequence expected by the testsuite. Assertions compare size, ordering, iterator position, or value preservation after the targeted container operation.

## Dependencies
Direct dependencies include `<set>` for ordered associative container declarations for `std::multiset`; `<testsuite_hooks.h>` for testsuite `VERIFY` macros and harness support; `<testsuite_allocator.h>` for custom allocator fixtures used to probe allocator-aware container behavior.

## Integration Points
The file integrates with the libstdc++ testsuite rather than production library code: it targets a public std::multiset API surface and checks that implementation details still satisfy standard-mandated behavior. Allocator fixture types connect this source to shared testsuite infrastructure that models propagation traits, unequal allocators, and exception/noexcept behavior.

## Risks
The primary regression risk is behavioral: order, iterator validity, allocator state, or moved-from invariants can drift without obvious compile failures.

## Test/Build Signals
## Test/build signals
The primary testsuite action is `runtime`; guarded for `c++11`. Passing means all `VERIFY` checks hold at runtime.
