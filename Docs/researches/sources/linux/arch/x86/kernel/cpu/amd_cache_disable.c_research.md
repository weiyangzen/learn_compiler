# Research: sources/linux/arch/x86/kernel/cpu/amd_cache_disable.c

## Purpose
This file implements AMD L3 cache control attributes exposed through cacheinfo sysfs. It supports querying and programming L3 index-disable slots and L3 subcache partitioning for CPUs/northbridges that advertise those features.

## Important APIs/Data Structures
- `amd_calc_l3_indices()`: derives L3 subcache counts and the maximum valid disable index from PCI config state.
- `amd_get_l3_disable_slot()`, `amd_set_l3_disable_slot()`, `amd_l3_disable_index()`: low-level slot inspection/programming helpers.
- Sysfs handlers: `cache_disable_0_show/store`, `cache_disable_1_show/store`, `subcaches_show/store`.
- Visibility/publishing helpers: `cache_private_attrs_is_visible()`, `init_amd_l3_attrs()`, `cache_get_priv_group()`, `amd_init_l3_cache()`.
- Uses `struct amd_northbridge` and its embedded `struct amd_l3_cache`.

## Control Flow
When cacheinfo asks for private cache attributes, `cache_get_priv_group()` checks that the cache is L3 and has an attached AMD northbridge descriptor. If needed, `amd_init_l3_cache()` resolves the current node’s northbridge and computes L3 index limits with `amd_calc_l3_indices()`. `init_amd_l3_attrs()` then builds an attribute list dynamically based on whether index-disable and/or subcache-partitioning features are present.

Reading `cache_disable_{0,1}` returns either the programmed index or `FREE`. Writing one of those attributes requires `CAP_SYS_ADMIN`, parses the requested index, ensures the slot is unused and in range, then calls `amd_l3_disable_index()` to program all populated subcaches through PCI config space and flush the node-local cache with `wbinvd_on_cpu()`. The `subcaches` attribute similarly reads or sets the partitioning mask through helper functions in the AMD northbridge layer.

## Dependencies
- Linux cacheinfo/sysfs/capability APIs.
- AMD northbridge support from `<asm/amd/nb.h>`.
- PCI config-space reads/writes to northbridge miscellaneous registers.
- A local `cpu.h` include for CPU helper declarations.

## Integration Points
- Called from the cacheinfo subsystem through `cache_get_priv_group()` and `amd_init_l3_cache()`.
- Relies on AMD northbridge feature discovery and helper functions like `amd_nb_has_feature()`, `amd_get_subcaches()`, and `amd_set_subcaches()`.
- Exposes per-cache sysfs attributes under the existing cache device hierarchy.

## Risks
- These interfaces directly reprogram hardware cache behavior; incorrect writes can degrade performance or destabilize behavior on unsupported parts.
- The code assumes a shared CPU chosen via `cpumask_first(&ci->shared_cpu_map)` is valid for cache flush operations on the target node.
- Dynamic attribute construction happens once and is feature-driven; mismatched feature probing would expose the wrong sysfs knobs.

## Test/Build Signals
- Built only when both `CONFIG_AMD_NB` and `CONFIG_SYSFS` are enabled, as enforced by the directory Makefile.
- Runtime validation comes from correct sysfs visibility per feature, successful reads/writes, and expected PCI/L3 behavior on supported AMD systems.
