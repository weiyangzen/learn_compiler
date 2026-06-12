# Research: sources/linux/mm/kmsan/hooks.c

## Purpose

`hooks.c` connects KMSAN to kernel subsystems that allocate, free, copy, map, or hand memory to devices/userspace. It translates external events from slabs, large kmalloc, vmalloc/ioremap, DMA, USB, task lifecycle, and public KMSAN APIs into internal shadow/origin updates or checks.

## Important APIs/Data Structures

- Task hooks: `kmsan_task_create()` and `kmsan_task_exit()`.
- Slab and large allocation hooks: `kmsan_slab_alloc()`, `kmsan_slab_free()`, `kmsan_kmalloc_large()`, and `kmsan_kfree_large()`.
- Vmalloc/ioremap metadata hooks: `kmsan_vunmap_range_noflush()`, `kmsan_ioremap_page_range()`, and `kmsan_iounmap_page_range()`.
- Copy/move hooks: `kmsan_copy_to_user()` and `kmsan_memmove()`.
- Device hooks: `kmsan_handle_urb()`, `kmsan_handle_dma()`, and `kmsan_handle_dma_sg()`.
- Public checking APIs: `kmsan_poison_memory()`, `kmsan_unpoison_memory()`, `kmsan_unpoison_entry_regs()`, `kmsan_check_memory()`, `kmsan_enable_current()`, and `kmsan_disable_current()`.

## Control Flow

Allocation hooks poison newly allocated memory unless the allocation is zeroed, in which case they unpoison it. Free hooks poison memory with the use-after-free origin bit, except for constructors and RCU-safe slabs where state must be preserved. Vmalloc/ioremap hooks map or unmap shadow and origin pages alongside the real virtual mapping and clean up partial failures.

Before copying data to userspace or submitting outbound device data, hooks check shadow metadata and report leaks. For inbound DMA or USB data, hooks unpoison memory because the device initializes it. Bidirectional DMA does both: check before transfer and unpoison after. Public APIs wrap the internal poison/check/unpoison routines with runtime and user-access guards.

## Dependencies

This file depends on allocator metadata (`struct kmem_cache`, slab flags, page size), vmalloc internals (`__vmap_pages_range_noflush`, `__vunmap_range_noflush`, cache flushing), DMA direction enums, USB URBs, scatterlists, user access save/restore, and internal KMSAN metadata functions from `kmsan.h`.

## Integration Points

The integration surface is broad: slab and page allocators, vmalloc/ioremap, `copy_to_user()`, memmove exports, USB core, DMA mapping code, IRQ register handling, and external subsystems that call `kmsan_check_memory()` or explicit poison/unpoison APIs. Several functions are exported so non-mm code can participate in KMSAN checking.

## Risks

Runtime recursion is the main hazard; most hooks bail out if `kmsan_in_runtime()` is true. Constructors, RCU slabs, highmem DMA addresses, compat syscall kernel-address copies, and non-overlapping address spaces are special cases where normal checking would be wrong. Ioremap cleanup must unmap both shadow and origin pages exactly once on failures. Device direction handling mistakes can cause either false info-leak reports or missed uninitialized data exposure.

## Test/Build Signals

KUnit tests cover slab/kmalloc/page allocation, use-after-free, vmalloc/vmap, memmove/memcpy propagation, and explicit check/unpoison APIs. Additional runtime signals are KMSAN reports for `copy_to_user()` and outbound DMA/URB paths, and no reports after inbound DMA or zeroed allocations. Build coverage requires the hooks to compile without KMSAN/ftrace instrumentation as configured by the Makefile.
