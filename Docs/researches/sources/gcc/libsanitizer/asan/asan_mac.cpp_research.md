# Research: sources/gcc/libsanitizer/asan/asan_mac.cpp

## Purpose
Implements Apple-specific ASan runtime support, primarily Mach-O global discovery and extensive interception of Grand Central Dispatch/libdispatch APIs so worker threads spawned through dispatch queues are registered with ASan.

## Important APIs/data structures
- `FindDynamicShadowStart`, `AsanApplyToGlobals`, `FlushUnneededASanShadowMemory`.
- `asan_block_context_t`: wrapper storing an original dispatch block/function pointer plus parent thread id.
- `asan_register_worker_thread`, `asan_dispatch_call_block_and_release`, `alloc_asan_context`.
- Interceptors for `dispatch_async_f`, `dispatch_group_async_f`, `dispatch_after_f`, `dispatch_apply_f`, block-based `dispatch_async`, `dispatch_group_async`, `dispatch_after`, `dispatch_apply`, `dispatch_source_*_handler`, and `dispatch_mach_create(_f)`.

## Control flow
Runtime setup is simple on macOS: dynamic shadow is mapped with `MapDynamicShadow`, runtime compatibility checks are no-ops, and Mach-O image-global metadata is located by `dladdr` plus `getsectiondata("__DATA", "__asan_globals")`. For dispatch APIs, the file wraps submitted work in either an `asan_block_context_t` or a closure block that captures the parent thread id. When the work eventually runs on a queue thread, the wrapper registers that thread with ASan if needed, then invokes the original handler. This ensures stack traces and shadow state are associated with an ASan thread context even for libdispatch-managed workers.

## Dependencies
- ASan interceptors, mapping, stack, thread, and sanitizer-common Mac helpers.
- Mach-O loader APIs (`dladdr`, `getsectiondata`) and libdispatch ABI.
- Atomic and libc helpers from sanitizer-common.

## Integration points
- Supplies Apple implementations required by declarations in `asan_internal.h`.
- Extends interceptor coverage beyond standard libc into the Apple concurrency runtime.
- Works with the allocator/runtime thread registry so dispatch work runs under ASan-managed thread contexts.

## Risks
- Dispatch interception relies on block ABI details and libdispatch exported symbols; Apple runtime changes could break wrappers.
- Some dispatch APIs are supported only partially, as noted by comments listing TODO coverage.
- Worker thread registration happens lazily; any missed entry point could lead to incomplete thread metadata or odd reports.

## Test/build signals
- Apple-only compilation and blocks support are key build signals.
- The verbose `VReport`/`Report` traces around dispatch wrappers provide runtime observability when debugging thread-registration issues.
- Mach-O section parsing is a strong signal that tests involving global registration on macOS should exercise `__asan_globals` sections.
