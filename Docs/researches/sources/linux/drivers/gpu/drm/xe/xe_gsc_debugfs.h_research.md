# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_debugfs.h

## Purpose
`xe_gsc_debugfs.h` declares the GSC debugfs registration hook.

## Important APIs and Data Structures
The single public function is `xe_gsc_debugfs_register(struct xe_gsc *gsc, struct dentry *parent)`. The header forward-declares `struct xe_gsc` and `struct dentry`.

## Control Flow
Consumers call this after a debugfs parent directory exists. The implementation creates the `gsc_info` file and binds the target GSC object to it.

## Dependencies
The header has no direct includes beyond include guards, keeping debugfs declarations lightweight for callers.

## Integration Points
This interface is consumed by higher-level debugfs registration code in the Xe uC/GT area.

## Risks
The header does not provide a stub for disabled debugfs builds, so build configuration must ensure the implementation is included consistently with callers.

## Test and Build Signals
Compilation validates signature consistency. Runtime validation is the registered `gsc_info` debugfs node.
