# Research: sources/gcc/libgomp/config/linux/allocator.c

## Purpose
This file specializes the generic OpenMP allocator implementation for Linux, especially for pinned host memory and managed memory that may interact with device plugins.

## Important APIs/Data Structures
Local helpers are `linux_memspace_alloc`, `linux_memspace_calloc`, `linux_memspace_free`, `linux_memspace_realloc`, and `linux_memspace_validate`; local state includes `using_device_for_page_locked`, the lazily created `pin_ctx`, and a `pthread_once_t` guard.

## Control Flow
Managed-memory requests go to `gomp_managed_alloc/free`. Pinned-memory requests first try a device/plugin page-locked allocator, and if that path is unavailable they lazily provision page-aligned `mmap` regions, `mlock` them, register the pages with a simple allocator context, and reuse subranges through `gomp_simple_alloc`. Reallocation uses in-place simple-allocator growth only for pinned-to-pinned moves without plugin backing; all other unsupported cases fall back to allocate-copy-free. These overrides are then fed into the generic allocator by including `../../allocator.c`.

## Dependencies
It depends on `libgomp.h`, `mmap`, `mlock`, `munmap`, `sysconf`, plugin hooks such as `gomp_page_locked_host_alloc`, the simple allocator context API, and the generic allocator core.

## Integration Points
This file is the Linux host memory-space backend beneath `omp_alloc` family APIs. It is also where plugin-managed pinned memory integrates with ordinary host fallback behavior.

## Risks
Pinned-memory fallback intentionally never `munlock`s reused pages, so the amount of locked memory can only grow during the process lifetime. Device-plugin and host-fallback paths also share cached policy state, so inconsistent plugin responses would be problematic.

## Test/Build Signals
Signals include successful pinned allocation with and without plugin support, correct managed-memory routing, clean fallback to copy-based realloc when in-place growth is impossible, and successful inclusion into the generic allocator layer.
