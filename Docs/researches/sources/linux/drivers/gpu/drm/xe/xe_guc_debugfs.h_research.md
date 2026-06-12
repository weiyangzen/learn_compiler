# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_debugfs.h

## Purpose
Declares the GuC debugfs registration function used by GT/UC debugfs setup.

## Important APIs/Data Structures
- Forward declares `struct dentry` and `struct xe_guc`.
- Declares `xe_guc_debugfs_register(struct xe_guc *guc, struct dentry *parent)`.

## Control Flow
No executable control flow is present. The header defines the contract that a caller supplies a GuC instance and parent debugfs directory.

## Dependencies
The header is dependency-light and only needs forward declarations. Actual DRM debugfs and GuC subsystem includes stay in the implementation.

## Integration Points
Included by debugfs setup code that wants GuC files under a GT UC directory. The implementation internally decides which files are safe for VF, PF, and SLPC-capable devices.

## Risks
The API does not encode hierarchy assumptions; callers must pass the parent directory expected by `xe_guc_debugfs.c` for dentry traversal to find the owning GT.

## Test/Build Signals
Build coverage verifies declaration/definition agreement. Runtime debugfs creation and file reads validate actual behavior.
