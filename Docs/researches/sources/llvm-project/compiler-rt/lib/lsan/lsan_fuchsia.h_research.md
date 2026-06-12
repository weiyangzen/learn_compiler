# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_fuchsia.h

## Purpose
Declares the Fuchsia-specific standalone LSan `ThreadContext`. It extends common LSan thread metadata with stack and allocator-cache ranges supplied by Fuchsia sanitizer thread hooks.

## Important APIs/Data Structures
The important data structure is `class ThreadContext final : public ThreadContextLsanBase`, with stored `stack_begin_`, `stack_end_`, `cache_begin_`, and `cache_end_` fields and accessors used by range collection. It declares platform-specific `OnCreated` and `OnStarted` overrides.

## Control Flow
The control flow is split between creation and start: `OnCreated` records stack bounds before the thread runs, while `OnStarted` records allocator cache bounds after LSan allocator state is available. Common scanning later reads these accessors under the thread-registry lock.

## Dependencies
Depends on `lsan_thread.h` for the base context and sanitizer thread types. It is included by Fuchsia implementation files rather than the generic POSIX path.

## Integration Points
Integrates with `lsan_fuchsia.cpp`, `lsan_common_fuchsia.cpp`, and the common thread registry. The cache accessors feed TLS exclusion in the Fuchsia snapshot scanner.

## Risks
Risks include uninitialized bounds if the hook sequence is bypassed and stale cache bounds if allocator-cache layout changes. The class is final, so extension must happen by changing this declaration and its implementation together.

## Test/Build Signals
Build signals are Fuchsia-only compilation and successful override matching with `ThreadContextLsanBase`. Tests should verify stack/cache ranges for main and worker threads are visible to leak scanning.

