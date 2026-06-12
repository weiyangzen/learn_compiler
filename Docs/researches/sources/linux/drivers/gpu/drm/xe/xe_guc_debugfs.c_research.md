# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_debugfs.c

## Purpose
Registers GuC-specific debugfs files under a GT `uc` debugfs directory and routes their show callbacks to GuC diagnostic printers.

## Important APIs/Data Structures
- `xe_guc_debugfs_register()` is the public registration entry point.
- `guc_debugfs_show()` is the common `drm_info_list` show callback.
- `vf_safe_debugfs_list` exposes `guc_info` and `guc_ctb`.
- `pf_only_debugfs_list` exposes GuC log views.
- `slpc_debugfs_list` exposes `guc_pc` when SLPC/GuC PC is not skipped.

## Control Flow
Registration always creates VF-safe files. On non-VF devices it also registers PF-only log files, and then registers SLPC power-conservation output unless `xe->info.skip_guc_pc` is set. Each file callback climbs from the debugfs dentry to the owning `xe_gt`, takes a runtime PM guard, builds a DRM seq-file printer, and invokes the specific printer function stored in `drm_info_list.data`.

## Dependencies
Depends on DRM debugfs helpers, DRM managed objects, Xe GT/device types, GuC CT/log/PC printers, and `guard(xe_pm_runtime)` for safe MMIO and GuC access while reading debug output.

## Integration Points
The file integrates with GT debugfs setup that passes the `uc` parent dentry. It calls into `xe_guc_print_info`, `xe_guc_ct_print`, `xe_guc_log_print`, `xe_guc_log_print_lfd`, `xe_guc_log_print_dmesg`, and `xe_guc_pc_print`.

## Risks
The common callback assumes a specific debugfs directory shape where the grandparent dentry stores `struct xe_gt` in `i_private`. Moving files under a different hierarchy would break lookup. GuC log dumping can be large, especially in debug builds.

## Test/Build Signals
Build validates the printer signatures through `drm_info_list.data` casts. Runtime debugfs inspection and driver smoke tests are the direct signals; no KUnit hook is present in this file.
