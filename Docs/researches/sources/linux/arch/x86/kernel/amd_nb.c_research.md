# Research: sources/linux/arch/x86/kernel/amd_nb.c

## Purpose
This file is shared infrastructure for AMD/Hygon northbridge discovery and feature management. It caches per-node northbridge PCI devices, exposes feature flags, supports GART flushing, provides MMCONFIG discovery, and applies a family-specific erratum workaround.

## Important APIs/Data Structures
- Query helpers: `amd_nb_num()`, `amd_nb_has_feature()`, `node_to_amd_nb()`, `early_is_amd_nb()`, `amd_get_mmconfig_range()`.
- Cache and control helpers: `amd_get_subcaches()`, `amd_set_subcaches()`, and `amd_flush_garts()`.
- Static data: `amd_nb_misc_ids[]`, `amd_nb_bus_dev_ranges[]`, `amd_northbridges`, and `flush_words`.

## Control Flow
- `init_amd_nbs()` is the entry point: vendor-gate on AMD/Hygon, then call `amd_cache_northbridges()`, `amd_cache_gart()`, and `fix_erratum_688()`.
- `amd_cache_northbridges()` sizes the node array from `amd_num_nodes()`, fetches per-node function 3 (`misc`) and optionally function 4 (`link`) devices, and derives feature flags such as GART presence and L3 capabilities from CPU family/model checks.
- `amd_cache_gart()` preloads per-node GART flush words from PCI config space; if allocation fails it drops the `AMD_NB_GART` feature.
- `amd_flush_garts()` serializes flushes, sets the hardware flush bit on each node, then polls until hardware clears it.
- `fix_erratum_688()` inspects family `0x14` state and, if needed, sets two MSR bits on every CPU.

## Dependencies
- `amd_node_get_func()` from `amd_node.c`, CPU feature discovery, PCI config access, and `amd_gart_present()`.
- Topology helpers are used indirectly for L3 partitioning APIs.

## Integration Points
- GART IOMMU code depends on northbridge feature flags, node device lookup, and `amd_flush_garts()`.
- Other subsystems can query MMCONFIG placement and L3 subcache partitioning through the exported helpers.

## Risks
- Missing function-3 northbridge devices invalidate the cache and disable all downstream feature use.
- `early_is_amd_nb()` intentionally returns false on Zen systems, so older direct-PCI probing code must not be reused blindly there.
- GART flushing is fully serialized and polling-based; it is safe but expensive.

## Test/Build Signals
- `fs_initcall(init_amd_nbs)` places setup after PCI enumeration.
- Several helpers are exported with `EXPORT_SYMBOL_GPL`.
- Logging includes GART-support disablement and erratum-688 application.
