# Research: sources/llvm-project/libcxx/test/std/thread/thread.jthread/join.deadlock.pass.cpp

## Purpose
This runtime conformance test checks `std::jthread` self-join deadlock diagnostic behavior for the libc++ standard thread test suite.

## Important APIs and Data Structures
- Primary standard surface: `std::jthread`, `jthread`, `thread`, `lock`, `chrono`, `atomic`, `vector`, `this_thread`.
- Local functions/helpers include `main`.
- Important globals or aliases visible in the test include `main`.
- Assertion shape: 0 `static_assert` checks and 2 runtime `assert` checks.

## Control Flow
`main` constructs one or more `std::jthread` objects, observes state before and after join/detach/move/swap operations, and lets destructors exercise stop-and-join behavior when relevant; thread coordination appears through 3 thread/jthread creation sites; atomics are used as handshakes so the assertions observe the intended interleaving.

## Dependencies
- Includes: `<atomic>`, `<cassert>`, `<chrono>`, `<concepts>`, `<functional>`, `<system_error>`, `<thread>`, `<type_traits>`, `<vector>`, `"make_test_thread.h"`, `"test_macros.h"`.
- Uses libc++ test support headers such as `test_macros.h` and, where threads are spawned, `make_test_thread.h`.
- Lit metadata: UNSUPPORTED: windows; UNSUPPORTED: tsan; UNSUPPORTED: no-threads; UNSUPPORTED: no-exceptions; UNSUPPORTED: c++03, c++11, c++14, c++17.
- Timed behavior depends on `std::chrono` clocks and scheduler timing tolerance.
- Stop-state behavior depends on C++20 `stop_token`/`stop_source` support.
- Runtime interleavings depend on OS thread scheduling and the libc++ thread test harness.

## Integration Points
- Belongs to the libc++ conformance tests for `std::jthread` under the `std/thread` hierarchy.
- Connects `std::jthread` object lifetime, stop-source/token propagation, and underlying `std::thread` operations such as join, detach, id, swap, and hardware concurrency.

## Risks
- `std::jthread` regressions often involve ownership transfer, destructor blocking, stop request propagation, or constructor overload selection; these can manifest as deadlock or leaked joinable threads.
- Platform directives matter: running on unsupported no-thread or pre-standard modes would give misleading failures.

## Test/Build Signals
- Runtime pass test: the executable should return zero after all assertions and joins complete.
- Observed checks: 2 runtime asserts and 0 static asserts.
- Build modes are constrained by: UNSUPPORTED: windows; UNSUPPORTED: tsan; UNSUPPORTED: no-threads; UNSUPPORTED: no-exceptions; UNSUPPORTED: c++03, c++11, c++14, c++17.
- A useful regression signal is absence of hangs under the libc++ lit timeout because this test creates or coordinates threads.
