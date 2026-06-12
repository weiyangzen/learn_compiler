# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_debugfs.c

## Purpose
`xe_uc_debugfs.c` registers debugfs entries for the Xe microcontroller subtree.

## Important APIs/Data Structures
The public function is `xe_uc_debugfs_register(struct xe_uc *uc, struct dentry *parent)`. It creates a `uc` directory and delegates registration to `xe_gsc_debugfs_register()`, `xe_guc_debugfs_register()`, and `xe_huc_debugfs_register()`.

## Control Flow
The function calls `debugfs_create_dir("uc", parent)`, warns and returns if directory creation fails, then registers GSC, GuC, and HuC debugfs entries under that root.

## Dependencies
It depends on Linux debugfs, DRM debugfs headers, Xe GuC/HuC/GSC debugfs modules, `xe_macros.h`, `xe_uc_debugfs.h`, and `xe_uc_types.h`.

## Integration Points
GT or device debugfs setup calls this function to expose firmware/controller diagnostics. The created hierarchy groups all microcontroller debug nodes under one `uc` directory.

## Risks
Debugfs creation failure is non-fatal and only warns. The function assumes the component-specific debugfs registration functions can handle the current firmware/controller state.

## Test/Build Signals
Build validates component debugfs prototypes. Runtime signal is the presence of a `uc` debugfs directory with GSC, GuC, and HuC child entries.
