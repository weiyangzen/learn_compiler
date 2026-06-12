# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_registry.h

## Purpose
Declares the shared sanitizer thread registry and base thread context. It provides the lifecycle model used by sanitizer tools to track application threads and fibers.

## Important APIs and Data Structures
`ThreadStatus` enumerates invalid, created, running, finished, and dead states. `ThreadType` distinguishes regular threads, macOS GCD worker threads, and fibers. `ThreadContextBase` stores sanitizer tid, unique id, reuse count, OS id, user id, name, status, detached flag, type, parent tid, creation stack id, linked-list next pointer, and an atomic destroyed flag. `ThreadRegistry` declares creation, start, finish, detach, join, lookup, callback, user id, and fork APIs.

## Control Flow
The header defines the permitted state machine through method names and comments. Callers create a context, start it when the OS thread begins, finish it on exit, and either join/detach or allow quarantine/reuse according to registry configuration. Lock helpers and `ThreadRegistryLock` enforce external synchronization for direct context access.

## Dependencies
It includes sanitizer common definitions, dense map, intrusive list, and mutex support. Thread-safety annotations are applied through `SANITIZER_MUTEX` and lock helper attributes.

## Integration Points
Tool-specific registries pass a `ThreadContextFactory` that can create derived contexts with sanitizer-specific metadata. Report code, thread history printing, interceptors, and tool runtimes query this registry for tid, parent, and lifecycle data.

## Risks
Subclasses must not delete `ThreadContextBase`; the destructor is protected and checks if called. Public locked accessors require callers to hold `ThreadRegistryLock`. Misuse of `user_id` can break join/detach mapping. The main thread is special and is not reused by quarantine logic in the implementation.

## Test and Build Signals
Compile-time signals include correct subclassing and lock annotation use. Runtime tests should validate lifecycle transitions, callback hooks, lookup by OS id and user id, reuse behavior, and fork cleanup.
