# Research: sources/linux/tools/include/linux/slab.h

## Purpose

`slab.h` exposes a tools-compatible subset of Linux slab allocation APIs. It lets host utilities compile kernel-derived allocation and kmem-cache code while delegating actual behavior to tools implementations.

## Important APIs/Data Structures

The file declares `kmalloc()`, `kfree()`, `kmalloc_array()`, `kzalloc()`, `slab_is_available()`, cache allocation/free helpers, bulk helpers, and sheaf helpers. `struct kmem_cache` stores a pthread mutex, object size/alignment, constructor, object lists, accounting fields, callback state, and private data. `struct kmem_cache_args` describes alignment, sheaf capacity, usercopy metadata, free pointer offset, and constructor. `struct slab_sheaf` groups cached objects.

## Control Flow

Inline helpers mostly adapt arguments: `kzalloc()` ORs `__GFP_ZERO`, `kmem_cache_alloc()` calls `kmem_cache_alloc_lru()` with no LRU, and `kmem_cache_create()` uses C11 `_Generic` to dispatch to default-args, args-struct, or legacy constructor forms.

## Dependencies

The header includes `<linux/types.h>`, `<linux/gfp.h>`, and `<pthread.h>`. It also uses `struct list_head`, `gfp_t`, `bool`, `size_mul()`, and `default_gfp()` from the tools Linux support headers.

## Integration Points

It integrates memory allocation, object-cache, and sheaf-based allocation code with tools builds. Consumers can keep Linux call sites such as `kmem_cache_create()`, `kmem_cache_alloc()`, and `kmem_cache_free()` unchanged.

## Risks

The tools slab model is not the kernel allocator. Flags such as `SLAB_TYPESAFE_BY_RCU`, usercopy metadata, memcg accounting, and cache constructors may have limited or host-specific semantics. `_Generic` dispatch also depends on call-site argument types matching the intended variant.

## Test/Build Signals

Signals include successful linking against the tools slab implementation, tests for `kmalloc`/`kfree`, zeroing via `kzalloc`, cache create/alloc/free/destroy behavior, constructor invocation, bulk allocation paths, and sheaf refill/return accounting.
