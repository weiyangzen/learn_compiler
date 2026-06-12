# Research: sources/gcc/libsanitizer/lsan/lsan_mac.cpp

## Purpose
This file adds Darwin-specific interception for Grand Central Dispatch. Its goal is to ensure asynchronous libdispatch work items run with an LSan thread context and that wrapper allocations used for dispatch callbacks are reclaimed correctly.

## Important APIs/data structures
- `lsan_block_context_t` packages the original block/context pointer, dispatch callback, and parent TID.
- `lsan_register_worker_thread()` lazily creates an LSan thread record for a worker thread that does not yet have one.
- `alloc_lsan_context()` allocates wrapper state with `lsan_malloc` and records the parent thread ID.
- `lsan_dispatch_call_block_and_release()` executes the real callback and then frees the wrapper.

## Control flow
For `dispatch_*_f` APIs, the interceptor allocates `lsan_block_context_t`, then passes a common trampoline to the real libdispatch function. For block-based APIs, the interceptor constructs a wrapped Objective-C block that first ensures the current worker has been registered with LSan and then invokes the original user block.

## Dependencies
The file uses the interception layer, `lsan.h`, `lsan_allocator.h`, `lsan_thread.h`, `pthread`, and Darwin libdispatch symbols.

## Integration points
This file complements the generic pthread interceptors in `lsan_interceptors.cpp`. It is only needed on Darwin because libdispatch can execute work on internal worker threads that are not naturally tracked through `pthread_create` interception alone.

## Risks
Coverage is partial by design; the comments list supported libdispatch entry points and note unsupported or untested behaviors such as some synchronous dispatch paths. Block support disappears when `MISSING_BLOCKS_SUPPORT` is defined, which changes the effective interception surface.

## Test/build signals
The whole file is behind `SANITIZER_APPLE`. The explicit function list in the comments is effectively a test manifest: if new dispatch APIs matter for leak reachability, they must be added here and covered by Darwin-specific async tests.
