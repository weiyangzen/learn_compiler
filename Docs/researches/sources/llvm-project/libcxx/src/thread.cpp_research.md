# Research: sources/llvm-project/libcxx/src/thread.cpp

## Purpose
Defines out-of-line `std::thread` operations, hardware concurrency detection, sleep support, and at-thread-exit notification state.

## Important APIs/Data Structures
Implements `thread::~thread`, `join`, `detach`, `hardware_concurrency`, `this_thread::sleep_for`, `__thread_local_data`, and `__thread_struct` methods. `__thread_struct_imp` stores async states and condition-variable/mutex pairs.

## Control Flow
Destroying a joinable thread terminates. `join` and `detach` call platform thread support functions, clear the native handle on success, and throw `system_error` on failure. Thread-local state is placement-new constructed and intentionally not destroyed. At thread exit, notifications are sent and async states become ready.

## Dependencies
Uses libc++ thread support, system-error throwing, future internals, vectors, platform `unistd.h` or Windows APIs, and optional pthread link pragmas.

## Integration Points
Backs public `<thread>`, futures/promises ready-at-thread-exit behavior, and condition-variable notification at thread exit.

## Risks
Thread lifecycle invariants, static lifetime avoidance, at-exit ordering, allocation failures, and platform hardware-concurrency differences are risk areas.

## Test/Build Signals
Signals include join/detach/destructor tests, `hardware_concurrency`, `sleep_for`, `notify_all_at_thread_exit`, future readiness tests, and platform thread builds.
