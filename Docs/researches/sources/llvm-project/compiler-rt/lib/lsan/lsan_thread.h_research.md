# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_thread.h

## Purpose
Declares common standalone LSan thread registry interfaces and the base thread context used by POSIX, Fuchsia, and Darwin-specific implementations.

## Important APIs/Data Structures
Important declarations include `ThreadContextLsanBase`, `ThreadContext`, `InitializeThreads`, `InitializeMainThread`, `GetLsanThreadRegistryLocked`, `GetThreadArgRetval`, `ThreadCreate`, `ThreadFinish`, `GetCurrentThread`, `SetCurrentThread`, and `EnsureMainThreadIDIsCorrect`. The base class overrides `OnStarted` and `OnFinished` and exposes `ThreadStart`.

## Control Flow
The control-flow contract is that platform code creates a thread id, gathers platform ranges, and calls `ThreadContextLsanBase::ThreadStart`; the registry later invokes `OnStarted` or `OnFinished` to connect allocator and current-thread state.

## Dependencies
Depends on `lsan_common.h`, sanitizer flags, platform definitions, and `ThreadRegistry` abstractions. It avoids platform-specific range fields, which live in `lsan_posix.h` and `lsan_fuchsia.h`.

## Integration Points
Integrates with interceptors, platform startup code, allocator lifecycle, and common leak scanning. `ThreadArgRetval` links pthread join/detach semantics to conservative root scanning.

## Risks
Risks include platform implementations failing to supply the `ThreadContext` class promised here, current-thread pointer mismatches, and registry locks being bypassed by callers.

## Test/Build Signals
Build signals are successful inclusion from all standalone LSan platform files. Tests should verify the base lifecycle methods are invoked for main and worker threads and that platform contexts remain ABI-compatible with the registry factory.

