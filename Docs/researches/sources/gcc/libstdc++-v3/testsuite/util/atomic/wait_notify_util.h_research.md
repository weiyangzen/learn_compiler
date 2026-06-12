# Research: sources/gcc/libstdc++-v3/testsuite/util/atomic/wait_notify_util.h

## Purpose
This header provides reusable tests for `std::atomic::wait` / `notify_one` and the free `std::atomic_wait` / `std::atomic_notify_one` APIs. It supports both equality-comparable and raw-byte-comparable types.

## Important APIs/Data Structures
- Helper overloads `check_wait_notify(Tp,Tp)` and `check_atomic_wait_notify(Tp,Tp)`.
- `check<Tp>` runs both helpers in its constructor and asserts the result.
- Synchronization primitives include `std::atomic<Tp>`, `std::thread`, `std::condition_variable`, `std::mutex`, and `std::unique_lock`.
- For non-`equality_comparable` types, comparisons fall back to `std::memcmp`.

## Control Flow
- Each helper spawns a worker thread that waits until the main thread starts waiting on a condition variable, then waits on the atomic value.
- The main thread sleeps briefly, stores `val2`, notifies the waiter, joins the worker, and returns the loaded atomic value.
- `check<Tp>` dispatches either equality-based `VERIFY` checks or `memcmp`-based checks depending on the concept constraint.

## Dependencies
- Includes standard threading, atomic, chrono, mutex, condition-variable, concepts, and C string headers.
- Includes `testsuite_hooks.h` for `VERIFY`.

## Integration Points
- Intended as a common utility for multiple atomic wait/notify tests in the libstdc++ testsuite.
- Encodes both member and free-function wait/notify APIs, so consumers can validate both interfaces uniformly.

## Risks
- The helpers rely on `sleep_for(100ms)` for timing slack, which can be flaky on overloaded systems.
- The non-equality path explicitly documents a padding-bit limitation and uses raw memory comparison as a temporary workaround.

## Test/Build Signals
- Successful instantiation of `check<Tp>` means both wait/notify variants observed the state transition.
- `VERIFY` failures or deadlocks indicate broken wakeup semantics or incorrect atomic comparison behavior.
