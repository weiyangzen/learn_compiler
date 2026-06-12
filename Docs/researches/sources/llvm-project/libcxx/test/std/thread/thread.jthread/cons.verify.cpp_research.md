# Research: sources/llvm-project/libcxx/test/std/thread/thread.jthread/cons.verify.cpp

## Purpose
This negative compile-time test checks `std::jthread` constructor constraints and diagnostics for the libc++ standard thread test suite.

## Important APIs and Data Structures
- Primary standard surface: `std::jthread`, `jthread`, `thread`.
- Local helper types include `F`, `Arg`.
- Local functions/helpers include `test`.
- Important globals or aliases visible in the test include `test`.

## Control Flow
The file intentionally forms ill-formed expressions and relies on libc++ verifier diagnostics. The pass condition is that the compiler emits the expected diagnostics (15 annotated expectations) without producing a runnable binary.

## Dependencies
- Includes: `<thread>`.
- Lit metadata: UNSUPPORTED: no-threads; REQUIRES: std-at-least-c++20.
- Stop-state behavior depends on C++20 `stop_token`/`stop_source` support.
- Runtime interleavings depend on OS thread scheduling and the libc++ thread test harness.

## Integration Points
- Belongs to the libc++ conformance tests for `std::jthread` under the `std/thread` hierarchy.
- Connects `std::jthread` object lifetime, stop-source/token propagation, and underlying `std::thread` operations such as join, detach, id, swap, and hardware concurrency.
- The result integrates with the compile-only and verifier portions of the libc++ lit test suite rather than runtime execution.

## Risks
- `std::jthread` regressions often involve ownership transfer, destructor blocking, stop request propagation, or constructor overload selection; these can manifest as deadlock or leaked joinable threads.
- Platform directives matter: running on unsupported no-thread or pre-standard modes would give misleading failures.

## Test/Build Signals
- Verifier test: build should fail with the annotated diagnostics; this source has 15 expected diagnostic markers.
- Build modes are constrained by: UNSUPPORTED: no-threads; REQUIRES: std-at-least-c++20.
- A useful regression signal is absence of hangs under the libc++ lit timeout because this test creates or coordinates threads.
