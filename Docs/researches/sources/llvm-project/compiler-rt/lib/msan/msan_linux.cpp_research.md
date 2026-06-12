# Research: sources/llvm-project/compiler-rt/lib/msan/msan_linux.cpp

## Purpose
Implements Linux, NetBSD, and FreeBSD platform support for MSan: shadow/origin memory mapping, address-space sanity checks, atexit reporting, thread-specific-data plumbing, and fork locking.

## Important APIs/Data Structures
Key APIs are `InitShadowWithReExec`, `ProtectRange`-adjacent helpers, `InstallAtExitHandler`, `MsanTSDInit`, `GetCurrentThread`, `SetCurrentThread`, `MsanTSDDtor`, and `InstallAtForkHandler`. Internal helpers include `CheckMemoryLayoutSanity`, `InitShadow`, `ProtectMemoryRange`, and `MsanAtExit`. NetBSD has a thread-local `tsd_key` fallback object; other platforms use a `pthread_key_t` plus `THREADLOCAL MsanThread *msan_current_thread`.

## Control Flow
Shadow initialization first performs a dry-run availability check, optionally disables ASLR and re-execs on Linux if the layout is incompatible, then maps shadow/origin regions and protects invalid/origin-disabled ranges. TSD initialization creates the destructor key or NetBSD fallback. Thread destructors delay actual cleanup for pthread destructor iterations. Fork handlers lock allocator, stack depot, and chained-origin depot before fork and unlock them after fork in parent or child.

## Dependencies
Depends on platform headers for ELF, pthreads, signals, resource limits, personality, and unwind support. Runtime dependencies include MSan allocator, chained-origin depot, reporting, thread, sanitizer procmaps, stack depot, and sanitizer_common memory mapping helpers.

## Integration Points
Called from `__msan_init` for early platform setup, shadow mapping, TSD setup, atfork registration, and atexit behavior. The thread and allocator runtimes rely on current-thread lookup and fork locking from this file.

## Risks
Virtual address layout assumptions are strict and vary by platform. Re-exec behavior can fail under sandboxing. TSD destructor ordering must avoid stale current-thread pointers visible to signal handlers. Fork locking must include every shared depot/allocator structure.

## Test/Build Signals
Startup failures print fatal shadow mapping/PIE/ASLR diagnostics. MSan tests that run under ASLR, fork, thread exit, and atexit reporting exercise this file. Platform build guards restrict it to supported OSes.
