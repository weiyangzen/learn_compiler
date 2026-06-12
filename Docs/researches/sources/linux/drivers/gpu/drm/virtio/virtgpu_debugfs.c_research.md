# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_debugfs.c

## Purpose
Exposes virtio-gpu runtime feature, fence, and host-visible memory information through DRM debugfs files.

## Important APIs/Data Structures
`virtio_gpu_debugfs_list` defines `virtio-gpu-features`, `virtio-gpu-irq-fence`, and `virtio-gpu-host-visible-mm`. Helper functions print booleans, integers, fence ids, and `drm_mm` state.

## Control Flow
`virtio_gpu_debugfs_init()` registers the info files. Each show callback retrieves `struct virtio_gpu_device` from the DRM minor and prints the requested state.

## Dependencies
Uses DRM debugfs, seq_file, DRM printers, string boolean helpers, and `virtgpu_drv.h`.

## Integration Points
Referenced by the DRM driver only when `CONFIG_DEBUG_FS` is enabled. The outputs reflect feature bits and memory manager state initialized in `virtgpu_kms.c`.

## Risks
Debugfs output is observational and lock-light; rapidly changing host-visible allocations or fence ids may be snapshots. It must not expose unsafe mutable controls.

## Test/Build Signals
Build depends on debugfs configuration. Runtime signals include presence and readable content of the three debugfs files.
