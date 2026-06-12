# Research: sources/linux/include/drm/drm_debugfs.h

## Purpose
`drm_debugfs.h` defines DRM debugfs file descriptors, per-minor and per-device debugfs node structures, and conditional helper declarations for registering diagnostic files.

## Important APIs/Data Structures
`struct drm_info_list` describes legacy per-minor files with name, show callback, required driver features, and private data. `struct drm_info_node` represents one instantiated per-minor file. `struct drm_debugfs_info` is the newer per-device template, and `struct drm_debugfs_entry` stores the per-device instance. `DRM_DEBUGFS_GPUVA_INFO()` creates a standard GPU VA dump entry. APIs include `drm_debugfs_create_files()`, `drm_debugfs_remove_files()`, `drm_debugfs_add_file()`, `drm_debugfs_add_files()`, `drm_debugfs_gpuva_info()`, and client add/remove helpers.

## Control Flow
Drivers or core setup code define debugfs entries, then register them on a DRM minor or device root. Show callbacks receive `seq_file` private data that points back to the instantiated debugfs node. When `CONFIG_DEBUG_FS` is disabled, all registration helpers compile to no-op stubs and GPUVA printing returns zero.

## Dependencies
The header includes `linux/types.h`, `linux/seq_file.h`, and `drm_gpuvm.h`. It references `drm_minor`, `drm_device`, `drm_file`, `dentry`, `seq_file`, and `drm_gpuvm`.

## Integration Points
It is used by `drm_driver.debugfs_init`, encoder/CRTC late registration hooks, GPUVM diagnostics, per-client debugfs directories, and DRM device debugfs roots stored in `drm_device`.

## Risks
Debugfs is optional and must not be required for functional behavior. Per-minor duplication can expose inconsistent views if callbacks assume a single node. Show callbacks must respect driver feature masks and object lifetime, especially during device unregister.

## Test/Build Signals
Build both with and without `CONFIG_DEBUG_FS` to ensure no-op stubs cover callers. Runtime signals include expected debugfs file creation, readable `seq_file` output, client directory lifecycle, and clean removal during `drm_dev_unregister()`.
