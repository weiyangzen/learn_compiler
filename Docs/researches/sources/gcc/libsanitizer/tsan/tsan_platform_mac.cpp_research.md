# Research: sources/gcc/libsanitizer/tsan/tsan_platform_mac.cpp

## Purpose
This file implements the Apple-specific platform layer for TSan. It handles Darwin TLS/thread-state storage, memory profiling via Mach VM APIs, GCD worker thread registration, platform memory-layout validation, and Apple-specific `longjmp` stack decoding.

## Important APIs/data structures
- `main_thread_state`, `dead_thread_state`, and `thread_state_key` back the Darwin-specific `ThreadState` TLS model.
- `InitializeThreadStateStorage`, `cur_thread`, `set_cur_thread`, and `cur_thread_finalize` are the key thread-state APIs for Apple builds.
- `RegionMemUsage` and `WriteMemoryProfile` gather resident and dirtied page counts for shadow, meta, app, and heap regions using `vm_region_64`.
- `ThreadCreateCallback` and `ThreadTerminateCallback` integrate unobservable GCD worker threads with normal TSan thread lifecycle APIs.
- `InitializePlatformEarly` validates iOS virtual memory constraints before the runtime reserves its regions.
- `InitializePlatform` checks address-space compatibility, installs thread-state storage, hooks pthread introspection, and caches the process-global TLS longjmp XOR key for newer macOS versions.
- `ExtractLongJmpSp` decodes the saved stack pointer, including pointer authentication stripping on AArch64.
- `ImitateTlsWrite` marks TLS initialization as a synthetic write because Apple keeps only a `ThreadState*` in TLS.

## Control flow
`InitializePlatformEarly` runs before full runtime bring-up and rejects unsupported iOS address-space configurations. `InitializePlatform` then disables core dumps if needed, validates the mapping with `CheckAndProtect`, initializes per-thread storage, and installs pthread introspection callbacks so threads created outside normal interceptor paths still become visible. During execution, `cur_thread` lazily provisions a `ThreadState` object for threads after libpthread is live, and `cur_thread_finalize` swaps dead threads to an immutable sentinel state so late interceptors do not touch freed memory.

## Dependencies
This code depends on Mach VM APIs, pthread TLS/destructor behavior, sanitizer ptrauth helpers, sanitizer process map helpers, stack depot stats, and the core TSan runtime headers `tsan_platform.h`, `tsan_rtl.h`, and `tsan_flags.h`.

## Integration points
The Apple thread-storage APIs are declared in `tsan_rtl.h` and replace the generic TLS placeholder used on other platforms. Thread creation/termination callbacks call `ProcCreate`, `ProcWire`, `ThreadCreate`, `ThreadStart`, and `DestroyThreadState` from the core runtime. Memory profiling here is consumed by the background-memory-profiler logic in `tsan_rtl.cpp`.

## Risks
The implementation depends on Darwin-specific pthread destructor iteration semantics and on the stability of undocumented TLS slot usage for the longjmp XOR key. It also relies on Apple pointer-authentication rules for decoding saved stack pointers. If any of those assumptions change, failures are likely to appear as wrong stack restoration, leaked `ThreadState` objects, or crashes in late thread teardown.

## Test/build signals
Compilation is gated by `SANITIZER_APPLE`, with extra `SANITIZER_IOS` and `__aarch64__` conditionals. There are explicit fatal checks for unsupported virtual memory layouts and already-mapped address ranges. The use of `InstallPthreadIntrospectionHook` and Mach region queries is a strong signal that Apple builds require platform SDK support rather than generic POSIX behavior.
