# Research: sources/linux/drivers/gpu/drm/xe/xe_debugfs.h

## Purpose
`xe_debugfs.h` declares debugfs registration for Xe devices and provides a stub when debugfs is disabled.

## Important APIs/Data Structures
- `xe_debugfs_register(struct xe_device *xe)` creates debugfs files for the device when `CONFIG_DEBUG_FS` is enabled.
- The disabled build provides an inline no-op to keep probe code simple.

## Control Flow
Device probe calls `xe_debugfs_register()` after DRM registration and subsystem setup. In debugfs-disabled builds this call compiles away.

## Dependencies
The header only forward-declares `struct xe_device`; behavior depends on `CONFIG_DEBUG_FS`.

## Integration Points
`xe_device.c` calls this during probe. `xe_debugfs.c` implements the file creation and links to GT, tile, PXP, PSMI, SR-IOV, and TTM debugfs registration.

## Risks
The stub path must preserve side-effect-free behavior. Callers must not rely on debugfs registration for normal driver operation.

## Test/Build Signals
Build coverage with and without debugfs is important. Runtime signal is the presence of expected debugfs files after probing a device in debugfs-enabled kernels.
