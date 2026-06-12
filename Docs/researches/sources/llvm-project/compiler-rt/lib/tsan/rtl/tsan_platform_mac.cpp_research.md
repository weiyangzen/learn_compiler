# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_platform_mac.cpp

## Purpose
This file implements Apple-specific TSan platform behavior. It provides pthread-key-based `ThreadState` storage, memory profiling through Mach VM APIs, GCD worker thread registration via pthread introspection, iOS virtual memory layout validation, macOS longjmp stack extraction, and TLS write imitation.

## Important APIs/Data Structures
Important state includes `main_thread_state`, `dead_thread_state`, and `thread_state_key`. `InitializeThreadStateStorage` creates the pthread key and immutable dead-thread state. `cur_thread`, `set_cur_thread`, and `cur_thread_finalize` manage per-thread runtime state. `RegionMemUsage` and `WriteMemoryProfile` produce resident/dirty accounting for shadow, meta, app, heap, stacks, and threads. `ThreadCreateCallback` and `ThreadTerminateCallback` bridge pthread introspection to TSan thread lifecycle APIs.

## Control Flow
Before pthread key creation, `cur_thread` returns the static main-thread buffer. Platform initialization checks and protects the memory layout, initializes thread-state storage, installs pthread introspection callbacks, and captures the longjmp XOR key on macOS 10.14+. GCD worker creation wires a new processor to the current thread, creates a detached worker thread record, and starts it. Thread termination destroys TSan thread state if present.

## Dependencies
The file depends on Mach VM interfaces, pthread APIs, sanitizer ptrauth support, process maps, stack depot, TSan flags, `tsan_platform.h`, and `tsan_rtl.h`.

## Integration Points
Runtime initialization calls `InitializePlatformEarly` and `InitializePlatform`. Report/memory-profile infrastructure calls `WriteMemoryProfile`. Longjmp handling calls `ExtractLongJmpSp`, which also authenticates the pointer on arm64e-style platforms. Interceptors and thread finalization use the thread-state accessors.

## Risks
The pthread destructor trick depends on Darwin's documented repeated destructor behavior and `PTHREAD_DESTRUCTOR_ITERATIONS == 4`. Longjmp slot selection depends on architecture and OS version. GCD worker registration has no parent thread and must avoid double-starting normal pthreads. iOS layouts can fail if the high address range is mapped unexpectedly.

## Test/Build Signals
Useful signals include Apple builds, GCD worker race reports with worker thread descriptions, `dispatch_main`/`xpc_main` main-thread finalization behavior, macOS 10.14+ longjmp tests, and memory profiles showing nonzero Mach resident/dirty values.
