# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_uc_debugfs.c

## Purpose

This file registers the shared uC debugfs directory for a GT and exposes a compact usage summary for GuC, HuC, and GuC submission. It also delegates registration of GSC, GuC, and HuC-specific debugfs files under the same `uc` directory.

## Important APIs/Data Structures

The public API is `intel_uc_debugfs_register(struct intel_uc *uc, struct dentry *gt_root)`. Internally, `uc_usage_show` prints supported/wanted/used states for GuC, HuC, and GuC submission using `drm_printer` and `str_yes_no`. `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE(uc_usage)` creates the file operations for the `usage` file.

The function stores the created root dentry in `uc->guc.dbgfs_node`, making the shared uC debugfs directory discoverable from GuC state.

## Control Flow

Registration returns if the caller passes no GT root or if GuC is unsupported. Otherwise it creates `uc` below the GT debugfs root, records it, registers the `usage` file, and then calls GSC, GuC, and HuC debugfs registration helpers. Reading `usage` prints the three supported/wanted/used rows.

## Dependencies

The file depends on Linux debugfs and string helpers, DRM print helpers, GT debugfs helpers, GuC/GSC/HuC debugfs headers, and the unified uC state predicates from `intel_uc.h`.

## Integration Points

GT debugfs setup calls `intel_uc_debugfs_register`. This file is the parent aggregator for `intel_gsc_uc_debugfs_register`, `intel_guc_debugfs_register`, and `intel_huc_debugfs_register`, so it defines the debugfs directory layout for the uC subsystem.

## Risks

File presence is platform-dependent because unsupported GuC suppresses the whole `uc` directory. `debugfs_create_dir` failures are silently ignored, which is normal for debugfs but means diagnostics can be absent without affecting driver operation. The code assumes GuC and HuC support are paired for deciding whether to create the directory.

## Test/Build Signals

Runtime validation is the presence of `uc/usage` on supported platforms and accurate `supported`, `wanted`, and `used` rows for the selected `enable_guc` mode. Build signals include availability of child debugfs registration declarations and GT debugfs attribute macros.
