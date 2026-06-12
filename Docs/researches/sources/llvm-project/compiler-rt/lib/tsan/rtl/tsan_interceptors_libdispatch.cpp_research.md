# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interceptors_libdispatch.cpp

## Purpose
Implements ThreadSanitizer interceptors for Apple libdispatch/GCD synchronization primitives and callback execution.

## Important APIs/Data Structures
Important structures/macros include `block_context_t`, queue offset accessors, `dispatch_sync_pre_execute`, `dispatch_sync_post_execute`, `dispatch_callback_wrap`, `DISPATCH_INTERCEPT*` macros, and interceptors for async/sync/barrier, after, once, semaphores, groups, sources, data, and IO handlers.

## Control Flow
Submission interceptors allocate or stack-create callback context, release a submit synchronization object, and wrap user callbacks. Callback wrappers acquire submit and queue synchronization, run user work with interceptor ignores disabled, release queue synchronization, and free context when owned. Specialized interceptors model dispatch_once, semaphores, groups, and source/data callbacks.

## Dependencies
Depends on sanitizer common, interception framework, Blocks runtime, `tsan_dispatch_defs.h`, TSan interceptor scaffolding, TSan acquire/release APIs, and libdispatch exported queue offsets.

## Integration Points
Integrates GCD scheduling and synchronization with TSan’s happens-before model on Apple/libdispatch-enabled builds.

## Risks
Queue internals are accessed through exported offsets and must match libdispatch ABI. Block copy/release ownership is delicate. Some newer APIs are weak-imported for older SDK/runtime compatibility.

## Test/Build Signals
Build signal is enabled when `COMPILER_RT_INTERCEPT_LIBDISPATCH` is set and Blocks/libdispatch support is available. Runtime signals are reduced false positives around GCD queues, groups, semaphores, and dispatch_once.
