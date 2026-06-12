# Research: sources/llvm-project/compiler-rt/lib/asan/asan_posix.cpp

## Purpose
Provides POSIX-specific ASan runtime support: deadly signal reporting, alternate-stack unpoisoning, thread-specific data, fork locking, and leak-check-at-exit registration.

## Important APIs/Data Structures
Exports platform hooks `AsanOnDeadlySignal`, `PlatformUnpoisonStacks`, `AsanTSDInit`, `AsanTSDGet`, `AsanTSDSet`, `PlatformTSDDtor`, `InstallAtForkHandler`, and `InstallAtExitCheckLeaks`. NetBSD static builds use a custom `thread_local tsd_key` wrapper instead of pthread TSD.

## Control Flow
Deadly signals are converted into `SignalContext` and reported. No-return handling can unpoison the signal alternate stack and, when currently on that stack, also unpoison the default stack. TSD destructors preserve ASan thread context for configured destructor iterations before final thread teardown. Fork handlers lock LSan global/thread/allocator state, ASan poison records, and StackDepot before fork, then unlock afterward.

## Dependencies
Uses POSIX headers, ASan thread/report/poisoning/stack internals, LSan common hooks, sanitizer POSIX helpers, and StackDepot fork locks.

## Integration Points
Called from `asan_rtl.cpp` initialization and no-return cleanup. LSan depends on these locks for fork-safe allocator and thread state.

## Risks
Fork lock order matters; changing it risks deadlocks. TSD destructor iteration behavior is platform-sensitive. Alternate-stack handling must account for `SS_AUTODISARM` and `SS_ONSTACK`.

## Test/Build Signals
Compile-gated by `SANITIZER_POSIX`. Tests should cover pthread TSD teardown, fork under ASan+LSan, leak check at exit, and signal alternate stack no-return cleanup.
