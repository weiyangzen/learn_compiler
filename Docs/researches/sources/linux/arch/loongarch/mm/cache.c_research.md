# Research: sources/linux/arch/loongarch/mm/cache.c

## Purpose
This file initializes LoongArch cache metadata and provides whole-cache flush support used by low-level MM and exception setup. It also defines the architecture `protection_map` used to translate Linux VMA permission combinations into LoongArch page protections.

## Important APIs/data structures
- `cache_error_setup()`: installs the machine-error exception vector via `set_merr_handler()`.
- `__flush_cache_all()`: flushes all cache leaves, with an optimization for inclusive last-level caches.
- `cpu_cache_init()`: reads CPU configuration registers and populates `current_cpu_data.cache_leaves`.
- `flush_cache_leaf()`: walks cache sets and ways and issues `flush_cache_line()`.
- `struct cache_desc`: per-leaf cache descriptor with level, type, flags, ways, sets, and line size.
- `protection_map[16]`: maps VMA access bits to `pgprot_t` encodings.

## Control flow
- `cache_error_setup()` binds the cache-error vector early during exception setup.
- `cpu_cache_init()` reads `LOONGARCH_CPUCFG16` and `LOONGARCH_CPUCFG17 + leaf` to discover L1 and higher-level caches, tagging leaves as private or inclusive and recording geometry.
- `__flush_cache_all()` checks whether the last cache leaf is inclusive. If it is, only that leaf is flushed; otherwise every present leaf is flushed.
- `flush_cache_leaf()` iterates over nodes when a cache is shared and steps across set/way coordinates using a DMW base virtual address.
- `DECLARE_VM_GET_PAGE_PROT` exposes `protection_map` to the generic MM permission machinery.

## Dependencies
- Linux MM and cache interfaces: `linux/mm.h`, `linux/cacheinfo.h`, `linux/highmem.h`.
- LoongArch CPU/cache helpers: `read_cpucfg()`, `flush_cache_line()`, `cache_private()`, `cache_inclusive()`.
- Global platform state: `current_cpu_data`, `loongson_sysconf.nr_nodes`.
- Page flag definitions such as `_PAGE_VALID`, `_PAGE_NO_EXEC`, `_CACHE_CC`.

## Integration points
- Feeds cache topology into generic kernel cache reporting via `current_cpu_data.cache_leaves`.
- Supports exception-path cache error handling with `except_vec_cex`.
- Supplies architecture page-protection defaults consumed by VMA and page-table setup code across the port.

## Risks
- Cache geometry comes directly from CPUCFG registers; incorrect firmware or CPU descriptors would mis-size flush loops.
- Shared-cache flushing spans NUMA nodes by address-space stride, so address-space assumptions must match hardware layout.
- `protection_map` encodes execute/read/write semantics centrally; mistakes here affect all user mappings.

## Test/build signals
- Build-time signals: `BUG_ON(leaf > CACHE_LEAVES_MAX)` and compile-time `DECLARE_VM_GET_PAGE_PROT`.
- Runtime signals: successful boot-time cache enumeration, absence of cache-error vector faults, and correct permission behavior on mapped VMAs.
