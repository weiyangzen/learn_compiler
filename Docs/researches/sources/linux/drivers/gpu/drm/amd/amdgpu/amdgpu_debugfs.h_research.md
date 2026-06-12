# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.h

## Purpose

This header declares AMDGPU debugfs initialization hooks for device-level diagnostics, register files, firmware/fence/GEM/MES entries, per-VM debugfs, and user-mode queue debugfs.

## Important APIs and Data Structures

- `amdgpu_debugfs_regs_init()` creates register and low-level diagnostic files.
- `amdgpu_debugfs_init()` creates the broader device debugfs tree.
- `amdgpu_debugfs_fini()` is declared as teardown support.
- `amdgpu_debugfs_fence_init()`, `amdgpu_debugfs_firmware_init()`, `amdgpu_debugfs_gem_init()`, and `amdgpu_debugfs_mes_event_log_init()` are subsystem entry creators.
- `amdgpu_debugfs_vm_init()` creates per-file VM page-table info.
- `amdgpu_debugfs_userq_init()` creates per-userqueue debugfs entries.
- `struct amdgpu_usermode_queue` is forward declared for queue-specific debugfs.

## Control Flow

This header has no executable flow. Device initialization calls the declared init functions after the DRM debugfs root is available. File/client setup calls `amdgpu_debugfs_vm_init()`, and user queue creation calls `amdgpu_debugfs_userq_init()`.

## Dependencies

The prototypes rely on AMDGPU device, DRM file, and usermode queue types from the including translation units. The concrete behavior depends on `CONFIG_DEBUG_FS`; implementation stubs exist for some functions when debugfs is disabled.

## Integration Points

- DRM minor debugfs root and per-client debugfs directories.
- AMDGPU subsystem-specific diagnostic modules.
- User queue and VM lifetime paths.

## Risks

- The header declares several functions implemented in other AMDGPU files, not only `amdgpu_debugfs.c`; link coverage must include those files.
- `amdgpu_debugfs_fini()` is declared here but not implemented in the listed `amdgpu_debugfs.c` snapshot, so the broader source set must provide it or not reference it under this configuration.
- Callers should tolerate debugfs-disabled stubs where available.

## Test and Build Signals

- Build with and without debugfs is the main signal for prototype/stub completeness.
- Runtime signals are the presence of expected files under the DRM device debugfs root and per-client directories.
- Teardown testing should verify debugfs entries do not retain stale device, file, or queue pointers.
