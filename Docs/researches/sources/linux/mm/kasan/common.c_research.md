# Research: sources/linux/mm/kasan/common.c

## Purpose
`common.c` implements mode-independent KASAN allocator hooks and shared metadata handling for pages, slabs, kmalloc, krealloc, mempool, stack unpoisoning, and vmalloc area unpoisoning. It bridges core allocators with the mode-specific poison/unpoison primitives declared in `kasan.h`.

## Important APIs and Data Structures
Important entry points include `__kasan_unpoison_pages()`, `__kasan_poison_pages()`, `__kasan_poison_slab()`, `__kasan_init_slab_obj()`, `__kasan_slab_pre_free()`, `__kasan_slab_free()`, `__kasan_slab_alloc()`, `__kasan_kmalloc()`, `__kasan_kmalloc_large()`, `__kasan_krealloc()`, mempool poison/unpoison helpers, `__kasan_check_byte()`, `kasan_save_stack()`, `kasan_set_track()`, and `kasan_save_track()`. Optional runtime state includes `kasan_flag_enabled` for deferred or hardware-tag KASAN.

## Control Flow
Allocation paths assign tags when needed, unpoison accessible object memory, save allocation stacks, then poison kmalloc redzones. Free paths validate object identity and accessibility, poison the object as freed, save free metadata, and optionally place generic-mode objects into quarantine. Page allocation hooks sample hardware-tag page allocations, set per-page tags, and poison/free ranges. Mempool hooks mirror allocator behavior while avoiding unsafe allocation contexts. Vmalloc helpers propagate a tag across multiple `vm_struct` areas and adjust poisoning on `vrealloc()`.

## Dependencies
The file depends on exported KASAN APIs, scheduler state, stack depot, slab internals through `../slab.h`, KFENCE checks, page/folio helpers, vmalloc structures, and internal KASAN declarations in `kasan.h`. Generic mode uses quarantine and per-object metadata; tag modes use address and page tags.

## Integration Points
SLUB, page allocator, kmalloc/kfree, krealloc, mempool, vmalloc, task stack setup, and modules call these hooks through the public KASAN interface. `generic.c` provides metadata layout and byte-level checks for generic mode, while `hw_tags.c` and tag support provide hardware tag behavior.

## Risks
Misordered poison/unpoison operations can either hide bugs or create false positives. Free validation must distinguish invalid free from double free and must ignore KFENCE objects. `SLAB_TYPESAFE_BY_RCU` and constructor caches require stable tag choices and special quarantine behavior. Mempool hooks may run under locks and therefore avoid allocation. Vmalloc tag propagation must preserve non-kernel tags or later checks become disabled.

## Test and Build Signals
This file is always part of KASAN builds through the Makefile. Mode-dependent behavior is gated by `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_STACK`, and `CONFIG_KASAN_VMALLOC`. KASAN KUnit tests exercise kmalloc, page allocation, krealloc, mempool, vmalloc, use-after-free, invalid free, and double-free behavior.
