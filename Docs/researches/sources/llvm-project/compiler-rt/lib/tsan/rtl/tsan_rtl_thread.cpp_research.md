# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_thread.cpp

## Purpose
This file implements TSan thread lifecycle handling: creation, start, finish, join, detach, naming, leak reporting, and fiber switching. It transfers vector-clock synchronization between parent, child, joiner, and detached threads.

## Important APIs/data structures
Key APIs include `ThreadCreate`, `ThreadStart`, `ThreadFinish`, `ThreadFinalize`, `ThreadJoin`, `ThreadDetach`, `ThreadSetName`, `FiberCreate`, `FiberDestroy`, and `FiberSwitch`. Data structures include `ThreadContext`, `ThreadState`, `OnCreatedArgs`, `JoinArg`, `ThreadLeak`, and the global `ctx->thread_registry`.

## Control flow
`ThreadCreate` records the parent stack and releases the parent's clock into a temporary sync clock. `ThreadContext::OnCreated` stores this clock on the child context. `ThreadStart` registers the OS thread, attaches a slot, acquires the creation clock, records stack/TLS bounds, and imitates initial stack/TLS writes for non-main native threads. `ThreadFinish` checks ignore scopes, releases stack/TLS shadow, publishes a join clock for joinable threads, detaches the slot, recycles trace parts in `OnFinished`, and destroys `ThreadState`. `ThreadJoin` consumes the finished thread's sync clock and acquires it.

## Dependencies
The implementation depends on `tsan_rtl.h`, memory management, platform stack/TLS discovery, reporting, sync clocks, slot locking, deadlock detector hooks, and sanitizer placement new.

## Integration points
Interceptors for pthreads, C++ threads, Go/fiber support, and TSan internal thread registry call these APIs. Report generation uses thread context data for creation stacks, names, parent IDs, and thread leak reports.

## Risks
Lifecycle order is tight: vector clocks must be freed once, detached status is protected by the thread registry, and trace parts must not be recycled before replay can use `final_pos`. Fork handling forces report suppression and ignore scopes. Fiber switching rewires processors and current-thread state, so missed sync flags can produce false races.

## Test/build signals
TSan RTL tests in `tsan_thread.cpp`, `tsan_posix.cpp`, and race tests that involve dead threads exercise this behavior. Platform build signals include Go exclusions, Apple ignore-scope behavior, Android TLS special cases, and deadlock detector configuration.
