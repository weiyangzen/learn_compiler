# Research: sources/gcc/libsanitizer/asan/asan_fuchsia.cpp

## Purpose
This file provides the Fuchsia-specific ASan runtime integration layer. It handles shadow-memory setup, thread creation hooks, thread-specific data policy, stack unpoisoning behavior, and a set of platform stubs or no-op hooks where other platforms need more work.

## Important APIs/Data Structures
Important functions include `InitializeShadowMemory`, `PlatformUnpoisonStacks`, `AsanTSDGet/Set/Init`, `CreateMainThread`, `BeforeThreadCreateHook`, `ThreadCreateHook`, `ThreadStartHook`, `ThreadExitHook`, `HandleDlopenInit`, `FlushUnneededASanShadowMemory`, and the exported Zircon thread hook symbols `__sanitizer_before_thread_create_hook`, `__sanitizer_thread_create_hook`, `__sanitizer_thread_start_hook`, and `__sanitizer_thread_exit_hook`. The local `AsanThread::InitOptions` struct carries stack bounds during thread setup.

## Control Flow
Startup sets up shadow bounds and binds the dynamic shadow address to the fixed Fuchsia layout. Main-thread creation mmaps an `AsanThread`, registers it in the thread registry, sets it current, and initializes it from precomputed stack bounds. New-thread creation is split across hooks: pre-create builds and initializes the `AsanThread`, post-create either leaves it for the new thread or tears it down on failure, start hook publishes it as current and starts registry tracking, and exit hook runs `AsanThread::TSDDtor`. Stack unpoisoning chooses between the default thread stack and the current stack page depending on where execution is currently running.

## Dependencies
The file depends on Fuchsia/Zircon APIs, sanitizer-common Fuchsia startup support, ASan thread and stack internals, and LSan for leak-exit policy. It also relies on common shadow-layout state from sanitizer-common.

## Integration Points
This is the Fuchsia platform companion to generic ASan runtime code. Thread registry logic, allocator shadow flushing, and leak-sanitizer exit handling all integrate through this file. Several generic hooks are intentionally empty or unimplemented here because the platform runtime supplies equivalent behavior.

## Risks
There are explicit `UNIMPLEMENTED` paths for global scanning and deadly-signal handling, which means platform coverage is incomplete or delegated elsewhere. Thread lifecycle correctness is also critical because this file bypasses some generic thread-start paths and constructs `AsanThread` objects manually.

## Test/Build Signals
The entire file is gated by `#if SANITIZER_FUCHSIA`, so build coverage is platform-specific. Useful runtime signals are successful shadow-layout checks, correct thread hook sequencing, and stack unpoisoning behavior on alternate stacks or fuzzing crash stacks.
