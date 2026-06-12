# Research: sources/linux/arch/s390/mm/pageattr.c

## Purpose
Implements s390 kernel page-attribute changes for direct-map and vmalloc-backed pages, including storage-key initialization, large-page splitting, permission flips, and debug-pagealloc invalidation.

## Important APIs/Data Structures
- Public entry points: `__storage_key_init_range()`, `arch_report_meminfo()`, `__set_memory()`, `set_direct_map_invalid_noflush()`, `set_direct_map_default_noflush()`, `set_direct_map_valid_noflush()`, `kernel_page_present()`, `__kernel_map_pages()`.
- Split helpers: `split_pmd_page()` and `split_pud_page()` break 1M/2G direct-map leaves into finer tables when requested attributes require it.
- Walkers `walk_pte_level()`, `walk_pmd_level()`, `walk_pud_level()`, `walk_p4d_level()` mutate entries across a range.
- `pgt_set()`: architecture-specific table update path using `crdte()` when EDAT2 is available, otherwise `cspg()`.
- Global `cpa_mutex`: serializes change-page-attribute operations.

## Control Flow
`__set_memory()` sanitizes the requested flags, rounds the range, then under `cpa_mutex` walks kernel page tables via `change_page_attr()`. Large direct-map leaves are split if finer granularity or partial-range updates are needed. Each leaf update toggles RO/RW, NX/X, or invalid/default state in place using `pgt_set()`. After changing the direct mapping, `change_page_attr_alias()` mirrors RO/RW permission changes onto vmalloc aliases that back the same pages. Debug-pagealloc paths additionally invalidate or restore PTEs in batched ranges.

## Dependencies
- s390 page-table format, EDAT facilities, and TLB invalidation primitives.
- Direct-map accounting through `update_page_count()` and reporting via `/proc/meminfo`.
- vmalloc metadata to locate aliases for allocated pages.

## Integration Points
- Core backend for arch `set_memory_*` style APIs used by text protection, debug page allocators, and mapping hardening.
- Exports direct-map presence checks and meminfo reporting to generic proc/debug code.
- Tightly coupled to `vmem.c` because large-page splitting changes direct-map accounting granularity.

## Risks
- Partial updates on large direct-map leaves are subtle; incorrect splitting or accounting can desynchronize map state and reported page counts.
- Alias updates intentionally ignore execute permission propagation, which is security-sensitive policy.
- The `crdte`/`cspg` update path depends on exact table alignment and facility support.

## Test/Build Signals
- `CONFIG_PROC_FS` enables direct-map size reporting.
- `CONFIG_DEBUG_PAGEALLOC` and `CONFIG_KFENCE` activate the batched invalidation helper.
- Runtime logs elsewhere, W+X audits, and debug-pagealloc behavior provide the main evidence that attribute updates are working.
