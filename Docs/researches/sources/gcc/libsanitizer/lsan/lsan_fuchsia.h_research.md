# Research: sources/gcc/libsanitizer/lsan/lsan_fuchsia.h

## Purpose
This header declares the Fuchsia-specific `ThreadContext` subtype used by standalone LSan. It is the minimal OS-specific extension point that lets the generic thread registry allocate and start Fuchsia thread records.

## Important APIs/data structures
- `class ThreadContext final : public ThreadContextLsanBase`.
- `ThreadContext(int tid)` constructor.
- `OnCreated(void *arg)` and `OnStarted(void *arg)` virtual overrides.

## Control flow
The file itself contains no logic, but it documents the lifecycle split used on Fuchsia: one hook runs before the thread starts to record stack bounds, and another runs after startup to record runtime-owned state such as allocator caches.

## Dependencies
It includes `lsan_thread.h` and `sanitizer_platform.h` and hard-errors if `SANITIZER_FUCHSIA` is not set.

## Integration points
`lsan_thread.cpp` instantiates `ThreadContext` through the `CreateThreadContext` factory, and `lsan_fuchsia.cpp` provides the actual method definitions declared here.

## Risks
The header is intentionally narrow, so any expansion of Fuchsia thread state must stay synchronized with both the common thread base and the hook arguments used in `lsan_fuchsia.cpp`. The hard compile-time guard prevents accidental cross-platform inclusion but also makes mixed-platform refactors brittle.

## Test/build signals
The `#error` guard is the primary build signal. There are no standalone tests implied here; verification comes from successful Fuchsia runtime compilation and thread-lifecycle coverage in the corresponding `.cpp` file.
