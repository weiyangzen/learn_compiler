# Research: sources/llvm-project/libcxx/test/std/thread/thread.mutex/thread.lock/thread.lock.shared/thread.lock.shared.cons/copy_assign.compile.fail.cpp

## Purpose
This negative compile-time test checks `std::shared_lock` copy-assignment prohibition or diagnostics for the libc++ standard thread test suite.

## Important APIs and Data Structures
- Primary standard surface: `std::shared_lock`, `shared_mutex`, `shared_timed_mutex`, `shared_lock`.
- The leading standard synopsis targets: `<shared_mutex>`; `template <class Mutex> class shared_lock;`; `shared_lock& operator=(shared_lock const&) = delete;`.
- Local functions/helpers include `main`.
- Important globals or aliases visible in the test include `m0`, `m1`, `main`.

## Control Flow
The file intentionally forms ill-formed expressions and relies on libc++ verifier diagnostics. The pass condition is that the compiler emits the expected diagnostics (0 annotated expectations) without producing a runnable binary.

## Dependencies
- Includes: `<shared_mutex>`.
- Lit metadata: UNSUPPORTED: c++03, c++11.

## Integration Points
- Belongs to the libc++ conformance tests for `std::shared_lock` under the `std/thread` hierarchy.
- Validates an RAII lock wrapper that mediates ownership between user code and mutex-like requirement types.
- The result integrates with the compile-only and verifier portions of the libc++ lit test suite rather than runtime execution.

## Risks
- Lock wrapper regressions can desynchronize the stored mutex pointer from `owns_lock`, causing double unlocks, missing unlocks, or invalid timed-lock results.
- Platform directives matter: running on unsupported no-thread or pre-standard modes would give misleading failures.

## Test/Build Signals
- Negative compile test: the named operation must remain ill-formed.
- Build modes are constrained by: UNSUPPORTED: c++03, c++11.
