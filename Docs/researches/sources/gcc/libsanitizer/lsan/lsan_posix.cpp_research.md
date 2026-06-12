# Research: sources/gcc/libsanitizer/lsan/lsan_posix.cpp

## Purpose
This file implements the standalone POSIX-side thread and process integration for LSan. It records stack/TLS/cache ranges for each thread, installs the atexit leak check, and coordinates lock ordering around `fork()`.

## Important APIs/data structures
- `OnStartedArgs` carries stack, TLS, allocator-cache, and `DTLS` state into `ThreadContext::OnStarted`.
- `ThreadStart(...)` populates those fields with `GetThreadStackAndTls`, `GetAllocatorCacheRange`, and `DTLS_Get`.
- `GetThreadRangesLocked(...)` exposes thread ranges back to the common leak scanner.
- `InstallAtExitCheckLeaks()` and `InstallAtForkHandler()` are the lifecycle hooks.

## Control flow
`InitializeMainThread()` creates and starts the main thread record. `ThreadStart()` builds the per-thread snapshot and passes it into `ThreadContextLsanBase::ThreadStart`. Fatal signals are routed through `HandleDeadlySignal` with `OnStackUnwind`, and the fork handlers acquire `global`, `threads`, `allocator`, and `StackDepot` locks before `fork()` and release them in reverse order afterward.

## Dependencies
The file depends on `pthread`, `lsan.h`, `lsan_allocator.h`, `lsan_thread.h`, `sanitizer_stacktrace.h`, and `sanitizer_tls_get_addr.h`.

## Integration points
The common engine queries thread ranges through `GetThreadRangesLocked`, while interceptors call `InitializeMainThread`, `ThreadStart`, and the at-exit/at-fork installers. This is the POSIX implementation behind the `ThreadContext` declaration in `lsan_posix.h`.

## Risks
Signal-time unwinding and thread-range snapshots are inherently racy around thread teardown. The atfork path is disabled entirely for Solaris, NetBSD, and Apple because of missing futex support, so those platforms have different leak-check robustness after `fork()`. DTLS handling depends on helper code outside this file staying consistent.

## Test/build signals
The entire file is guarded by `SANITIZER_POSIX`. The atexit leak check is only installed when both `detect_leaks` and `leak_check_at_exit` are set, which is an important runtime configuration signal when tests appear to “miss” exit-time reports.
