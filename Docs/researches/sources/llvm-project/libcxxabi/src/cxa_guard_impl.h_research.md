# Research: sources/llvm-project/libcxxabi/src/cxa_guard_impl.h

## Purpose
Implements the platform-selectable machinery behind `__cxa_guard_*` for function-local static initialization.

## Important APIs/Data Structures
Defines guard byte/init byte protocol bits (`COMPLETE_BIT`, `PENDING_BIT`, `WAITING_BIT`), `AtomicInt`, `GuardByte`, `InitByteNoThreads`, `InitByteGlobalMutex`, `InitByteFutex`, `GuardObject`, convenience aliases, global mutex/condvar wrappers, futex helpers, and `SelectedImplementation`.

## Control Flow
Acquire first checks the guard byte, then the init byte. No-thread mode detects recursion directly. Mutex mode serializes on a global mutex/condition variable and optionally stores the initializing thread id. Futex mode uses atomic state transitions and futex wait/wake on the raw guard word. Release sets the guard byte complete before waking waiters; abort clears pending state and wakes waiters.

## Dependencies
Uses libc++ atomic and thread support, optional pthread pragmas, syscalls/futex headers, TSan hooks, and `abort_message` when building the runtime.

## Integration Points
Included by `cxa_guard.cpp` and by guard tests under `TESTING_CXA_GUARD`, intentionally using an anonymous namespace for independent definitions.

## Risks
Memory ordering, futex address alignment, recursive initialization detection, and wakeup behavior are concurrency-critical. Futex implementation is only selected when `_LIBCXXABI_USE_FUTEX` is defined and supported.

## Test/Build Signals
Threaded local-static tests and sanitizer runs are key. Static assertions catch unsupported futex selection.
