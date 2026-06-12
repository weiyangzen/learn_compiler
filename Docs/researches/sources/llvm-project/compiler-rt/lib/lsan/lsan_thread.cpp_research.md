# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_thread.cpp

## Purpose
Implements common standalone LSan thread registry management. It creates thread contexts, tracks argument/return pointers, records current thread state on start and finish, and exposes locked queries used by leak scanning.

## Important APIs/Data Structures
Important APIs and data include static `ThreadRegistry *thread_registry`, `ThreadArgRetval *thread_arg_retval`, `InitializeThreads`, `GetThreadArgRetval`, `ThreadContextLsanBase::OnStarted`, `ThreadContextLsanBase::OnFinished`, `ThreadCreate`, `ThreadStart`, `ThreadFinish`, `EnsureMainThreadIDIsCorrect`, `LockThreads`, `UnlockThreads`, `GetLsanThreadRegistryLocked`, `GetRunningThreadsLocked`, `PrintThreads`, and `GetAdditionalThreadContextPtrsLocked`.

## Control Flow
Initialization placement-news the registry and arg/retval tracker into static storage. Starting a thread sets the current thread pointer and starts allocator thread state; finishing commits allocator state, destroys DTLS metadata, and clears current thread. Leak checks lock registry and arg/retval state together before enumerating threads or additional roots.

## Dependencies
Depends on `lsan.h`, `lsan_allocator.h`, `lsan_common.h`, sanitizer placement new, thread history, thread registry, and TLS dynamic-vector helpers.

## Integration Points
Integrates with POSIX and Fuchsia thread startup implementations, pthread interceptors, allocator per-thread lifecycle, common scanning of running threads, and leak reports that print thread history. Argument/return tracking is exposed as additional context pointers so joinable thread return values do not become false leaks.

## Risks
Risks include lock ordering errors, missing `ThreadFinish` on unusual exits, stale main-thread OS ids after fork, and missing arg/retval roots for unjoined threads. Empty extra-stack hooks mean parent sanitizers must override if they maintain fake stacks.

## Test/Build Signals
Build signals are standalone LSan builds that include this thread registry layer. Tests should cover thread create/start/finish, joinable return pointer reachability, detached threads, forked main-thread tid correction, and thread history printing.

