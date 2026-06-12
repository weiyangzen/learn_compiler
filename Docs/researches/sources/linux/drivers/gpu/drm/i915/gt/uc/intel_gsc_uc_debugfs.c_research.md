# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc_debugfs.c

## Purpose
This file registers a debugfs view for GSC UC firmware/load status.

## Important APIs/Data Structures
`gsc_info_show()` gets the GT from `seq_file` data and calls `intel_gsc_uc_load_status()`. `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE(gsc_info)` creates the file operations. `intel_gsc_uc_debugfs_register()` installs the `gsc_info` file.

## Control Flow
Registration creates a debugfs file under the supplied root. Reads invoke the show function, which delegates all formatting to the GSC UC status printer.

## Dependencies
It depends on i915 GT debugfs helpers, `intel_gsc_uc.h`, and debugfs/seq-file infrastructure.

## Integration Points
The file connects the GSC UC status dump to the GT debugfs tree, exposing firmware path, version, SVN, status, and HECI FWSTS registers through the delegated printer.

## Risks
Debugfs is optional and diagnostic-only. The show path must tolerate unsupported or disabled GSC states, which is handled by `intel_gsc_uc_load_status()`.

## Test/Build Signals
Build signal is successful debugfs attribute creation. Runtime signal is a readable `gsc_info` debugfs file with current GSC status.
