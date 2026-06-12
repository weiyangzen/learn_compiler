# Research: sources/linux/include/linux/kmsan.h

## Purpose
This header defines the main Kernel Memory Sanitizer subsystem hooks for task lifecycle, boot metadata setup, page/slab/vmalloc/ioremap metadata management, DMA/USB transfer handling, entry register unpoisoning, and runtime enable/disable.

## Important APIs/Data Structures
Task and boot hooks are `kmsan_task_create()`, `kmsan_task_exit()`, `kmsan_init_shadow()`, and `kmsan_init_runtime()`. Memory hooks cover memblock page freeing, page allocation/free/copy metadata, slab and large kmalloc allocation/free, vmap/vunmap metadata ranges, and ioremap/iounmap metadata.
I/O hooks include `kmsan_handle_dma()`, `kmsan_handle_dma_sg()`, and `kmsan_handle_urb()`. `kmsan_unpoison_entry_regs()`, `kmsan_get_metadata()`, `kmsan_enable_current()`, `kmsan_disable_current()`, `memset_no_sanitize_memory()`, `kmsan_enabled`, `panic_on_kmsan`, and `KMSAN_WARN_ON()` manage low-level runtime behavior.

## Control Flow
Boot initializes shadow/origin metadata, then allocator and mapping paths notify KMSAN whenever memory is allocated, freed, mapped, or unmapped. DMA paths check outbound buffers and initialize inbound buffers according to direction. Runtime disable/enable pairs suppress instrumentation for current task contexts that cannot tolerate recursion.

## Dependencies
It depends on DMA direction definitions, GFP flags, KMSAN check annotations, page/slab/task/scatterlist/USB declarations, page protection types, and `CONFIG_KMSAN`.

## Integration Points
KMSAN integrates with the buddy allocator, slab allocator, vmalloc/ioremap, DMA mapping, USB URBs, low-level entry code, and sanitizer-provided string/memory functions.

## Risks
Callers must check non-zero return values from vmap/ioremap metadata setup. Enable/disable calls must be nested correctly. DMA direction mistakes can either hide device-initialized data or miss leaks to hardware. `KMSAN_WARN_ON()` may disable KMSAN or BUG depending on policy.

## Test/Build Signals
Build with and without KMSAN. Runtime tests should exercise page/slab/vmap/ioremap metadata lifecycle, DMA direction handling, URB handling, entry-reg unpoisoning, nested runtime disable/enable, and warning/panic policy.
