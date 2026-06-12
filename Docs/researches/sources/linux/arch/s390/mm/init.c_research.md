# Research: sources/linux/arch/s390/mm/init.c

## Purpose
Handles s390 MM early initialization and architecture hooks for zero pages, paging startup, protected virtualization memory attributes, per-CPU memory, CMA/hotplug policy, and executable-module allocation ranges.

## Important APIs/Data Structures
- Boot globals: `swapper_pg_dir`, `invalid_pg_dir`, `page_noexec_mask`, `segment_noexec_mask`, `region_noexec_mask`, `empty_zero_page`, `zero_page_mask`.
- Init hooks: `arch_setup_zero_pages()`, `arch_zone_limits_init()`, `paging_init()`, `arch_mm_preinit()`, `setup_per_cpu_areas()`.
- Protected-virtualization helpers: `set_memory_encrypted()`, `set_memory_decrypted()`, `force_dma_unencrypted()`, `pv_init()`.
- Memory-hotplug hooks: `arch_add_memory()`, `arch_remove_memory()`, plus CMA notifier support.
- `execmem_arch_setup()`: defines the module/JIT executable allocation range under `CONFIG_EXECMEM`.

## Control Flow
Early boot allocates a suitably sized shared zero-page pool, initializes zone limits, and calls `vmem_map_init()` from `paging_init()`. `arch_mm_preinit()` seeds CPU masks and invokes protected-virtualization setup, which forces shared bounce buffers through SWIOTLB when required. Later init wires up per-CPU embedded allocation. If memory hotplug is enabled, the file prevents offlining ranges that intersect CMA, extends the direct map before adding new pages, and tears mappings down on remove. Under `CONFIG_EXECMEM`, it also randomizes the module executable area when KASLR is enabled.

## Dependencies
- memblock, zone setup, per-CPU allocator, CMA, memory hotplug, SWIOTLB, DMA direct mapping.
- s390 UV/protected-virtualization helpers and `virtio` restricted-memory callback plumbing.
- `vmem_add_mapping()`/`vmem_remove_mapping()` from the direct-map manager.

## Integration Points
- Central bridge between generic boot MM code and s390-specific mapping policy.
- Feeds DMA and SWIOTLB behavior for protected guests.
- Provides arch hooks consumed by hotplug, CMA, and execmem subsystems.

## Risks
- Encryption/decryption helpers directly toggle UV shared state page-by-page; misuse could desynchronize DMA expectations.
- Hotplug ordering matters: direct-map creation must succeed before `__add_pages()`, and teardown must follow page removal.
- Zero-page sizing and module exec randomization are policy knobs that affect memory pressure and layout reproducibility.

## Test/Build Signals
- `device_initcall(s390_cma_mem_init)` registers the CMA-offline guard when configured.
- `CONFIG_MEMORY_HOTPLUG`, `CONFIG_CMA`, and `CONFIG_EXECMEM` materially change behavior.
- Boot logs from read-only mapping setup and SWIOTLB initialization are the main runtime signals.
