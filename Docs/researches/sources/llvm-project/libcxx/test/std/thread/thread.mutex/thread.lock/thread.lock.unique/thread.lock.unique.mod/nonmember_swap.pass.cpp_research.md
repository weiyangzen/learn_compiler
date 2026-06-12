# Research: sources/llvm-project/libcxx/test/std/thread/thread.mutex/thread.lock/thread.lock.unique/thread.lock.unique.mod/nonmember_swap.pass.cpp

## Purpose
This runtime conformance test checks `std::unique_lock` non-member swap state exchange for the libc++ standard thread test suite.

## Important APIs and Data Structures
- Primary standard surface: `std::unique_lock`, `mutex`, `unique_lock`, `swap`.
- The leading standard synopsis targets: `<mutex>`; `template <class Mutex> class unique_lock;`; `template <class Mutex>`; `void swap(unique_lock<Mutex>& x, unique_lock<Mutex>& y);`.
- Local functions/helpers include `main`.
- Important globals or aliases visible in the test include `main`.
- Assertion shape: 1 `static_assert` checks and 4 runtime `assert` checks.

## Control Flow
`main` instantiates the lock wrapper or lock algorithm around local mutex-like objects and checks ownership, mutex association, and unlock side effects.

## Dependencies
- Includes: `<cassert>`, `<memory>`, `<mutex>`, `"checking_mutex.h"`, `"test_macros.h"`.
- Uses libc++ test support headers such as `test_macros.h` and, where threads are spawned, `make_test_thread.h`.

## Integration Points
- Belongs to the libc++ conformance tests for `std::unique_lock` under the `std/thread` hierarchy.
- Validates an RAII lock wrapper that mediates ownership between user code and mutex-like requirement types.

## Risks
- Lock wrapper regressions can desynchronize the stored mutex pointer from `owns_lock`, causing double unlocks, missing unlocks, or invalid timed-lock results.

## Test/Build Signals
- Runtime pass test: the executable should return zero after all assertions and joins complete.
- Observed checks: 4 runtime asserts and 1 static asserts.
