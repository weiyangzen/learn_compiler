# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_mac.cpp

## Purpose
Adds Darwin libdispatch interception support for standalone LSan. It wraps Grand Central Dispatch work items so worker threads executing blocks or function callbacks are registered in the LSan thread registry.

## Important APIs/Data Structures
Important structures and APIs include `lsan_block_context_t`, `lsan_register_worker_thread`, `lsan_dispatch_call_block_and_release`, `alloc_lsan_context`, interceptors for `dispatch_async_f`, `dispatch_sync_f`, `dispatch_barrier_async_f`, `dispatch_after_f`, `dispatch_group_async_f`, and block-based dispatch APIs when blocks support is available.

## Control Flow
Function-based dispatch calls allocate a context containing the original block/context, function pointer, and parent thread id; the replacement callback registers the worker if needed, invokes the original function, then frees the context. Block-based dispatch creates a wrapper block that registers the worker before calling the user's block.

## Dependencies
Depends on interception support, `lsan.h`, `lsan_allocator.h`, `lsan_thread.h`, pthread identity, and Darwin libdispatch ABI types. It is compiled under `SANITIZER_APPLE`.

## Integration Points
Integrates with thread lifecycle through `ThreadCreate` and `ThreadStart`, with allocator tracking through `lsan_malloc` and `lsan_free`, and with interceptors by replacing dispatch entry points that can execute work on runtime-managed threads.

## Risks
Risks include unsupported libdispatch APIs, block lifetime subtleties, worker threads not recognized if dispatch uses unwrapped paths, and allocations for wrapper contexts affecting leak results if not freed. The code intentionally treats workers as detached threads.

## Test/Build Signals
Build signals are Apple-only compilation and optional `MISSING_BLOCKS_SUPPORT`. Tests should submit function and block dispatch work, delayed and grouped work, event/cancel handlers, and verify allocations from dispatch worker threads are attributed to registered LSan threads.

