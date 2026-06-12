# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/priority_queue/allocator.cc

## Purpose
This file is a runtime libstdc++ testsuite case that exercises std::priority_queue. It is tied to regression history such as PR libstdc++/70101. Its active language mode is guarded for c++11.

## Important APIs/Data Structures
The central data structure is `std::priority_queue` and the test usually reduces behavior to either compile-time properties or a small sequence of inserts/erases/moves. Notable local helper types or aliases include `comp`, `check_init`. Important exercised APIs include runtime checks via `VERIFY` from `<testsuite_hooks.h>`; allocator propagation and allocator-aware construction coverage; adaptor heap-order invariants for `std::priority_queue`.

## Control Flow
Runtime control flow is organized around helper functions such as `test01`, `main`, with `main` dispatching the scenario sequence expected by the testsuite. The adaptor is typically mutated with pushes or moves and then drained or inspected to prove heap-order invariants remain intact.

## Dependencies
Direct dependencies include `<queue>` for priority queue adaptor declarations; `<testsuite_hooks.h>` for testsuite `VERIFY` macros and harness support.

## Integration Points
The file integrates with the libstdc++ testsuite rather than production library code: it targets a public std::priority_queue API surface and checks that implementation details still satisfy standard-mandated behavior. Allocator fixture types connect this source to shared testsuite infrastructure that models propagation traits, unequal allocators, and exception/noexcept behavior.

## Risks
The primary regression risk is behavioral: order, iterator validity, allocator state, or moved-from invariants can drift without obvious compile failures.

## Test/Build Signals
## Test/build signals
The primary testsuite action is `runtime`; guarded for `c++11`. Passing means all `VERIFY` checks hold at runtime.
