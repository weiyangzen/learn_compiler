# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_posix.cpp

## Purpose
Implements POSIX-common standalone LSan thread startup, range capture, deadly-signal handling, leak-at-exit registration, and fork locking. It is the bridge between pthread-style systems and the common leak scanner.

## Important APIs/Data Structures
Important APIs include `ThreadContext::OnStarted`, `ThreadStart`, `GetThreadRangesLocked`, `InitializeMainThread`, `LsanOnDeadlySignal`, `InstallAtExitCheckLeaks`, `InstallAtForkHandler`, and the fork callbacks `BeforeFork` and `AfterFork`. `OnStartedArgs` carries stack, TLS, allocator-cache, and DTLS ranges.

## Control Flow
Thread startup queries stack and TLS bounds, allocator cache bounds, and dynamic TLS state before starting the registry entry. Leak-at-exit installs `DoLeakCheck` via `Atexit` when enabled. Fork preparation locks global, thread, allocator, and StackDepot state; parent and child release them after fork.

## Dependencies
Depends on pthreads, `lsan.h`, `lsan_allocator.h`, `lsan_thread.h`, sanitizer stacktrace support, and `sanitizer_tls_get_addr.h`. It is gated by `SANITIZER_POSIX`.

## Integration Points
Integrates with `lsan_common.cpp` through `GetThreadRangesLocked`, which provides stack/TLS/cache/DTLS ranges to `ProcessThread`; with signal handling through sanitizer_common deadly-signal utilities; and with process lifecycle through at-exit and at-fork hooks.

## Risks
Risks include inaccurate stack/TLS bounds, dynamic TLS destruction races, unsupported fork locking on some OSes, and deadlocks if lock order diverges from leak-check lock order. Signal unwinding depends on platform context correctness.

## Test/Build Signals
Build signals include POSIX compilation and disabled at-fork support on Solaris, NetBSD, and Apple. Tests should cover main thread registration, worker thread stack/TLS scanning, leak checks at exit, fatal signal stack printing, and fork in parent/child paths.

