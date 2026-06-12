# Research: sources/llvm-project/compiler-rt/lib/asan/asan_fuchsia.cpp

## Purpose
This file provides Fuchsia-specific ASan runtime hooks for shadow setup, thread lifecycle tracking, thread-local storage, stack unpoisoning, and sanitizer system integration.

## Important APIs/Data Structures
Important functions include `InitializeShadowMemory`, `PlatformUnpoisonStacks`, `AsanTSDGet/Set/Init`, `CreateMainThread`, Fuchsia thread hooks, `FlushUnneededASanShadowMemory`, and LSan `UseExitcodeOnLeak`. `AsanThread::InitOptions` carries known stack bounds.

## Control Flow
Startup initializes shadow bounds and validates them against Zircon sanitizer-provided layout. Main-thread creation maps an `AsanThread`, registers it, sets current thread state, and initializes known stack bounds. Fuchsia system hooks call ASan before thread creation, after creation, at thread start, and at thread exit.

## Dependencies
It depends on Zircon sanitizer and thread APIs, ASan thread/internal/stack headers, interceptors, and LSan common code.

## Integration Points
The system runtime calls `__sanitizer_before_thread_create_hook`, `__sanitizer_thread_create_hook`, `__sanitizer_thread_start_hook`, and `__sanitizer_thread_exit_hook`. Fuchsia does not use general ASan interceptors here.

## Risks
Several operations are intentionally `UNIMPLEMENTED`, including global image enumeration and deadly signal handling. Thread destructor flow assumes Fuchsia hooks call `AsanThread::TSDDtor` directly.

## Test/Build Signals
Fuchsia-only builds validate compile guards and Zircon symbols. Runtime tests should cover thread creation failure cleanup, stack unpoisoning from default and non-default stacks, and shadow-bound assertions.
