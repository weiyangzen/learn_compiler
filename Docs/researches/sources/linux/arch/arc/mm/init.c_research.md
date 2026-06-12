# Research: sources/linux/arch/arc/mm/init.c

## Purpose
Initializes ARC physical memory topology, memblock reservations, lowmem/highmem boundaries, boot-time MM globals, and architecture-specific PFN validation.

## Important APIs/Data Structures
- `swapper_pg_dir` is the statically allocated kernel PGD.
- Global low/high memory tracking includes `low_mem_sz`, `high_mem_start`, `high_mem_sz`, and `arch_pfn_offset`.
- Key entry points: `arc_get_mem_sz()`, `early_init_dt_add_memory_arch()`, `arch_zone_limits_init()`, `setup_arch_memory()`, `arch_mm_preinit()`, and `pfn_valid()`.

## Control Flow
- Command-line `mem=` can override discovered low memory.
- DT memory parsing populates low memory first, then highmem if enabled.
- `setup_arch_memory()` seeds `init_mm`, computes PFN limits, reserves kernel/initrd/FDT regions in memblock, and initializes highmem-specific state.
- `arch_mm_preinit()` frees deferred highmem reservations and sanity-checks page-table object sizes.

## Dependencies
- Depends on device-tree early memory enumeration, memblock, initrd handling, and ARC layout constants such as `CONFIG_LINUX_RAM_BASE`.
- `kmap_init()` is pulled in when highmem is enabled.

## Integration Points
- Feeds generic zone setup and later MMU/cache/IOC logic that need actual RAM size.
- `arc_get_mem_sz()` is consumed by IOC setup in `cache.c`.

## Risks
- ARC highmem can be non-contiguous relative to lowmem; incorrect PFN accounting causes allocator or `mem_map` corruption.
- The code is explicit about why only lowmem is initially handed to bootmem-style allocation paths.
- DT and Kconfig memory-base mismatches are treated as fatal.

## Test/Build Signals
- Runtime signals include correct boot logs for discovered memory regions and stable early boot with or without highmem/initrd.
- `mem=` override behavior is observable via boot-time `pr_info`.
