# Research: sources/linux/arch/arm/kernel/cacheinfo.c

## Purpose
Discovers ARM cache hierarchy metadata for the generic Linux cacheinfo framework and exposes a consistent cache line size helper.

## Important APIs/Data Structures
Exports `cache_line_size()`, `early_cache_level()`, `init_cache_level()`, and `populate_cache_leaves()`. Uses `struct cpu_cacheinfo`, `struct cacheinfo`, `read_cpuid_cachetype()`, `read_clidr()`, and `of_find_last_cache_level()`.

## Control Flow
`cache_line_size()` prefers `coherency_max_size`, otherwise derives size from CTR format rules. `detect_cache_level()` reads CLIDR/CTR, counts present levels and leaves, and rejects pre-v7/old-format CPUs. `init_cache_level()` merges hardware-discovered levels with possible external unified caches described in DT. `populate_cache_leaves()` expands each level into unified or split instruction/data leaf descriptors.

## Dependencies
Depends on ARM CP15 cache ID registers, CPU architecture helpers, and optional device-tree cache metadata.

## Integration Points
Feeds the generic cacheinfo subsystem and DMA/cache-alignment consumers. The device tree path allows external cache levels not visible in CLIDR to appear in Linux’s topology.

## Risks
Register format assumptions are architecture-sensitive. Miscounting levels or line size can affect DMA alignment, sysfs cache topology, and cache maintenance expectations.

## Test/Build Signals
Successful population is reflected in cacheinfo-visible topology and cache alignment behavior. `-EOPNOTSUPP` on older CPUs is an intentional signal rather than a fault.
