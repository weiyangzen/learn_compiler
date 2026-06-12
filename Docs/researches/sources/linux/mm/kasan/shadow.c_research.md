# Research: sources/linux/mm/kasan/shadow.c

## Purpose
`shadow.c` implements shadow-memory runtime support for generic and software tag-based KASAN modes. It provides instrumented memory access checks for `mem*` functions, poisons and unpoisons shadow memory, manages shadow backing for memory hotplug and vmalloc/module ranges, and exposes ASAN/HWASAN memory intrinsic ABI symbols.

## Important APIs and Data Structures
- Access-check exports: `__kasan_check_read()` and `__kasan_check_write()`.
- Memory intrinsic wrappers: optional `memset()`, `memmove()`, `memcpy()`, plus exported `__asan_memset()`, `__asan_memmove()`, `__asan_memcpy()`, and software-tag aliases `__hwasan_mem*`.
- Shadow state APIs: `kasan_poison()`, `kasan_poison_last_granule()`, and `kasan_unpoison()`.
- Vmalloc/module APIs: `__kasan_populate_vmalloc()`, `__kasan_release_vmalloc()`, `__kasan_unpoison_vmalloc()`, `__kasan_poison_vmalloc()`, `kasan_alloc_module_shadow()`, and `kasan_free_module_shadow()`.
- Internal vmalloc helper state uses `struct vmalloc_populate_data` and page-table walkers.

## Control Flow
Memory access wrappers call `kasan_check_range()` before delegating to raw `__mem*` operations. Poisoning resets pointer tags, validates granule alignment, converts application memory to shadow with `kasan_mem_to_shadow()`, and fills shadow bytes with poison or tag values. Unpoisoning rounds object size up to granules and, in generic mode, marks the last partial granule with the accessible byte count.

For memory hotplug, `kasan_mem_notifier()` allocates shadow mappings as memory comes online and frees vmalloc-created shadow backing when memory is canceled/offlined. For vmalloc, `__kasan_populate_vmalloc()` allocates shadow pages and installs PTEs, while `__kasan_release_vmalloc()` frees only shadow pages fully covered by a free vmalloc region. Vmalloc unpoison/poison update shadow state around allocation/free and preserve executable mappings from software tags.

## Dependencies
The file depends on KASAN shadow mapping macros, page-table traversal/update APIs, vmalloc internals, memory hotplug notifiers, cache/TLB flushes, memblock/vmalloc allocation, kmemleak, UML-specific behavior, and generic/software tag checkers.

## Integration Points
- Compiler instrumentation and kernel memory intrinsics call the exported ASAN/HWASAN memory functions.
- Slab, page allocator, vmalloc, module loader, and memory hotplug paths call poison/unpoison and shadow-population APIs.
- KFENCE is included because shadow population must coexist with guarded allocations and `__GFP_SKIP_KASAN` users.
- Module shadow allocation marks `VM_KASAN` so module teardown can free shadow backing.

## Risks
- Poison/unpoison callers must pass granule-aligned addresses and sizes where required; violations trigger warnings and skip the update.
- Vmalloc shadow publication relies on ordering barriers provided by vmalloc callers; weakening those assumptions can produce false positives on other CPUs.
- Shadow release for vmalloc has subtle alignment rules to avoid freeing shadow pages shared with live allocations.
- Memory hotplug shadow mapped at boot is intentionally leaked on offline because freeing boot-created shadow is unsupported here.

## Test/Build Signals
- Build with `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_VMALLOC`, `CONFIG_MEMORY_HOTPLUG`, module loading, and UML variants where applicable.
- Tests should cover `mem*` instrumentation, partial-granule poisoning, vmalloc/module shadow allocation and release, and hotplug online/offline notifier behavior.
- Runtime diagnostics include warnings for misaligned poisoning and absence of stale poison after vmalloc publication.
