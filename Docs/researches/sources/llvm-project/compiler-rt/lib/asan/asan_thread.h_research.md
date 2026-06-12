# Research: sources/llvm-project/compiler-rt/lib/asan/asan_thread.h

## Purpose
`asan_thread.h` declares ASan's thread context and per-thread runtime object interfaces used by the allocator, report engine, stack unwinder, fake stack, platform TSD code, and LSan bridge.

## Important APIs/Data Structures
- `AsanThreadContext` extends `ThreadContextBase` with `announced`, `destructor_iterations`, and `AsanThread *thread`.
- `AsanThread` stores stack/TLS bounds, next fiber stack bounds, fake stack pointer/suppression, per-thread malloc storage, stats, unwinding flag, extra spill area, altstack base, and flexible `start_data_`.
- Public methods cover creation, initialization, destruction, stack access lookup, fiber switching, fake-stack access, stats/malloc storage access, and start-data copying.
- Module-level functions expose the thread registry, current-thread access, tid lookup, stack-address lookup, and main-thread id correction.

## Control Flow
Platform or interceptor code creates an `AsanThread`, stores its context in TSD, calls `ThreadStart()`, and later destroys it through TSD or explicit thread-exit hooks. Report and leak paths query registry and per-thread methods to classify addresses and enumerate roots.

## Dependencies
The header depends on ASan allocator, fake stack, internal definitions, stats, sanitizer common utilities, libc helpers, thread-arg/retval tracking, and thread registry types.

## Integration Points
- Included by reporting, stack, stats, POSIX/Windows platform, allocator, and RTL initialization files.
- LSan implementation in `asan_thread.cpp` consumes private thread data to expose stack/TLS ranges.
- `asan_stack.cpp` reads and sets the unwinding flag through this API.

## Risks
- `AsanThread` has no constructor and must remain valid when zero-initialized after `mmap()`.
- `AsanThreadContext` has a size limit of 256 bytes; adding fields can break the compile-time check.
- Flexible `start_data_` requires creation-time size checks to avoid overwriting the mmap allocation.

## Test/Build Signals
- Compile-time `COMPILER_CHECK(sizeof(AsanThreadContext) <= 256)` is an explicit build signal.
- Thread/fiber tests should validate stack bounds and fake-stack behavior across transitions.
- Diagnostics should correctly identify stack frames and variables through `StackFrameAccess`.
