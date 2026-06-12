# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/lock.h

## Purpose

`lock.h` provides a small mutex abstraction for the runtime without unconditionally depending on the C++ standard library mutex implementation.

## Important APIs/Data Structures

- `Lock` exposes `Take`, `Try`, `Drop`, `TakeIfNoDeadlock`, and `CheckLocked`.
- Implementations use pthread mutexes on non-Windows non-GPU targets, Windows `CRITICAL_SECTION` on Windows, `std::mutex` as fallback, or no-op pseudo locks for pseudo-file builds.
- `CriticalSection` is an RAII guard that takes a `Lock` on construction and drops it on destruction.

## Control Flow

Callers take a lock before entering critical runtime sections and drop it afterward, typically through `CriticalSection`. The pthread implementation tracks the holder to avoid self-deadlock in `TakeIfNoDeadlock`. `CheckLocked` verifies that a lock cannot be acquired.

## Dependencies

It depends on terminator diagnostics, runtime tools, pthreads or Windows headers or `<mutex>`, and compile-time macros such as `RT_GPU_TARGET`, `RT_USE_PSEUDO_LOCK`, and `RT_USE_PSEUDO_FILE_UNIT`.

## Integration Points

Runtime global state and external unit registries can use `Lock` while still supporting freestanding, GPU, and pseudo-file configurations.

## Risks

Pseudo-lock builds provide no synchronization. The pthread holder tracking uses volatile fields and is only a deadlock avoidance aid, not a general ownership model. Different backends expose different `TakeIfNoDeadlock` behavior.

## Test/Build Signals

Builds should cover pthread, Windows, fallback, GPU, and pseudo-lock configurations. Runtime tests should verify mutual exclusion, try-lock behavior, RAII release, and `CheckLocked` failure diagnostics.
