# Research: sources/linux/include/linux/edac.h

## Purpose
This header defines the generic EDAC memory-controller and RAS feature interfaces, including memory type/capability enums, controller topology structures, raw error descriptors, and optional scrub/ECS/memory-repair feature operations.

## Important APIs/data structures
- Operation-state constants and `opstate_init()` normalize EDAC global operating mode to polling or NMI-capable operation.
- Enumerations describe memory device width (`enum dev_type`), hardware error severity (`enum hw_event_mc_err_type`), memory technologies (`enum mem_type`), EDAC modes (`enum edac_type`), scrub capabilities (`enum scrub_type`), memory-controller layer types, RAS feature types, and memory repair types/commands.
- Memory topology structures include `struct edac_mc_layer`, `struct dimm_info`, `struct rank_info`, `struct csrow_info`, and `struct mem_ctl_info`.
- Error reporting uses `struct edac_raw_error_desc` plus helper `mc_event_error_type()`.
- Feature operation tables include `struct edac_scrub_ops`, `struct edac_ecs_ops`, and `struct edac_mem_repair_ops`.
- Feature registration data includes `struct edac_dev_data`, `struct edac_dev_feat_ctx`, `struct edac_dev_feature`, descriptor helpers, and `edac_dev_register()`.
- `edac_get_dimm()` maps up to three hierarchy layer indexes to a flat DIMM array index with bounds and consistency checks.

## Control flow
Memory controller drivers allocate and populate `struct mem_ctl_info`, describe supported layers and DIMMs, supply scrub/check callbacks, and report raw errors through EDAC core paths outside this header. `edac_get_dimm()` computes a flat DIMM index from layer coordinates. Optional RAS feature users provide operation tables; descriptor helpers return sysfs attribute groups when the matching feature config is enabled or `-EOPNOTSUPP` stubs otherwise.

## Dependencies
The header depends on atomic/device/completion/workqueue/debugfs/NUMA types, list and module infrastructure through embedded structures, optional `CONFIG_EDAC_SCRUB`, `CONFIG_EDAC_ECS`, and `CONFIG_EDAC_MEM_REPAIR`, and exported EDAC sysfs bus access through `edac_get_sysfs_subsys()`.

## Integration points
It integrates memory controller drivers with EDAC sysfs, debugfs, polling/workqueue checks, DIMM labeling, SMBIOS handles, RAS feature devices, scrub control, error check scrub, and memory repair operations.

## Risks
Topology dimensions are capped at three layers and the core has assumptions optimized for that value. `edac_get_dimm()` depends on correct layer sizes and DIMM indices. Error labels and locations have fixed buffers. Optional feature operation tables contain many callbacks with hardware-specific units and semantics, so partial implementations must be described accurately to userspace.

## Test/build signals
Build signals include EDAC drivers compiling against topology and feature ops in multiple config combinations. Runtime signals include registered EDAC sysfs devices, correct DIMM lookup and labeling, accurate corrected/uncorrected error counters, working scrub/ECS/memory-repair attributes when enabled, and `-EOPNOTSUPP` behavior when feature configs are disabled.
