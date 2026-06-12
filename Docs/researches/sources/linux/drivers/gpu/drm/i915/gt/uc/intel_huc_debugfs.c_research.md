# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_huc_debugfs.c

## Purpose

This file registers HuC-specific debugfs output under the GT uC debugfs tree. Its only user-facing file is `huc_info`, which reports firmware and authentication status for a supported HuC.

## Important APIs/Data Structures

The key function is `intel_huc_debugfs_register(struct intel_huc *huc, struct dentry *root)`. Internally, `huc_info_show` creates a `drm_printer` backed by the debugfs `seq_file`, checks support with `intel_huc_is_supported`, and delegates content generation to `intel_huc_load_status`.

The file uses `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE(huc_info)` and a static `intel_gt_debugfs_file` array to bind the show function into debugfs.

## Control Flow

Registration returns immediately when HuC is unsupported. Otherwise it registers `huc_info` under the provided root. When users read the file, `huc_info_show` rejects unsupported HuC with `-ENODEV`, then prints the status through the HuC core status dumper.

## Dependencies

It depends on DRM print helpers, GT debugfs helpers, `intel_huc.h`, and its own header. The actual status contents are owned by `intel_huc_load_status` in `intel_huc.c`.

## Integration Points

`intel_uc_debugfs_register` creates the `uc` debugfs directory and calls this registration function alongside GuC and GSC debugfs registration. This file is intentionally a thin adapter so HuC status formatting remains in the core HuC implementation.

## Risks

The main risk is stale or invalid private data if debugfs lifetime is not aligned with the parent GT/uC lifetime. The support checks avoid exposing a misleading file on unsupported platforms, but they also mean tests must account for platform-dependent file presence.

## Test/Build Signals

Build signals include debugfs and DRM print availability. Runtime validation is reading `uc/huc_info` on supported systems and verifying unsupported systems do not expose the file or return `-ENODEV` through the show path.
