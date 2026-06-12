# Research: sources/linux/drivers/gpu/drm/xe/xe_huc_debugfs.h

## Purpose
`xe_huc_debugfs.h` declares the HuC debugfs registration hook.

## Important APIs/Data Structures
- `xe_huc_debugfs_register(struct xe_huc *huc, struct dentry *parent)` creates HuC debugfs files under a caller-provided parent.
- Forward declarations keep the header limited to `struct dentry` and `struct xe_huc`.

## Control Flow
- Debugfs setup code calls the registration helper after HuC state and parent directories exist.
- Read handling is implemented in `xe_huc_debugfs.c`.

## Dependencies
- Depends only on forward-declared VFS/debugfs and HuC types at the header level.
- Implementation depends on DRM debugfs and runtime PM.

## Integration Points
- Included by GT/uC debugfs registration code that owns the debugfs hierarchy.
- Connects HuC firmware status printing into the driver's debugfs diagnostics.

## Risks
- Callers must pass a valid parent dentry; this header does not expose any lifecycle cleanup API because allocation is managed in implementation.

## Test/Build Signals
- Build validation is prototype consistency with `xe_huc_debugfs.c`.
- Runtime validation is creation of the `huc_info` debugfs file.
