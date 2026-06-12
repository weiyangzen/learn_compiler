# Research: sources/linux/lib/genalloc.c

## Purpose

This file implements the generic special-purpose memory pool allocator. It manages caller-supplied address ranges that are outside normal `kmalloc` ownership, supports lockless bitmap allocation/free via atomic compare-exchange, provides allocation algorithms, and integrates pools with device-managed resources and device tree lookup.

## Important APIs/Data Structures

- `struct gen_pool` owns the chunk list, minimum allocation order, default algorithm, algorithm data, optional name, and spinlock used for adding chunks.
- `struct gen_pool_chunk` stores virtual/physical bounds, owner pointer, available byte count, and allocation bitmap.
- Pool lifecycle and chunk APIs include `gen_pool_create()`, `gen_pool_add_owner()`, `gen_pool_destroy()`, `gen_pool_virt_to_phys()`, and `gen_pool_has_addr()`.
- Allocation APIs include `gen_pool_alloc_algo_owner()`, DMA wrappers, zeroing wrappers, alignment wrappers, and `gen_pool_free_owner()`.
- Built-in algorithms are `gen_pool_first_fit()`, `gen_pool_first_fit_align()`, `gen_pool_fixed_alloc()`, `gen_pool_first_fit_order_align()`, and `gen_pool_best_fit()`.
- Device integration APIs are `gen_pool_get()`, `devm_gen_pool_create()`, and `of_gen_pool_get()` under `CONFIG_OF`.

## Control Flow

Creation initializes an empty pool with first-fit allocation. Adding memory allocates a chunk plus bitmap, fills range metadata, initializes available bytes, and links the chunk under the pool spinlock with RCU list semantics. Allocation computes the number of allocation units, walks chunks under RCU, skips chunks with insufficient available bytes, asks the selected algorithm for a zero-bit range, atomically sets the range with rollback on conflict, updates availability, and returns the virtual address plus optional owner. Free finds the containing chunk, validates range end with `BUG_ON`, atomically clears the bits, restores availability, and returns the owner if requested. Destruction verifies all bits are clear before freeing chunks and the pool.

## Dependencies

- Uses bitmap helpers, RCU lists, atomics, spinlocks, `vmalloc`/`vfree`, and device resource helpers.
- Depends on `<linux/genalloc.h>` for public structs, algorithm types, and wrapper macros.
- Device tree integration depends on `<linux/of.h>`, `<linux/of_platform.h>`, and `<linux/platform_device.h>`.
- NMI safety depends on architecture support for NMI-safe `cmpxchg`.

## Integration Points

- Drivers can publish special memory regions with `gen_pool_add_owner()` and allocate from them using generic or DMA-oriented wrappers.
- Device-managed creation stores pools in devres so providers can expose named pools to consumers.
- Device tree consumers can resolve a pool through a phandle with `of_gen_pool_get()`.
- The algorithm callback interface lets callers supply placement policy while the common code owns bitmap mutation and accounting.

## Risks

- The lockless bitmap operations can livelock under extreme contention, as noted in the file comment.
- Allocation in NMI context is forbidden on architectures without `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`; the code enforces this with `BUG_ON(in_nmi())`.
- `gen_pool_destroy()` uses `BUG_ON` if allocations remain, so misuse can crash the kernel.
- Size rounding uses `min_alloc_order`; callers must free with the same effective size expectations or bitmap accounting will be corrupted.
- `gen_pool_set_algo()` changes function pointers without a write lock; callers need to avoid racing policy changes with allocations unless their use case tolerates it.

## Test/Build Signals

- Exported symbols indicate this is a shared library for drivers.
- Build variations include `CONFIG_OF` for device tree lookup and `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG` for NMI rules.
- Runtime validation signals include allocation returning zero/NULL on failure, `gen_pool_avail()`/`gen_pool_size()` accounting, DMA address translation, and `BUG_ON` failures for invalid frees or destruction with outstanding allocations.
