# Research: sources/linux/include/drm/drm_accel.h

## Purpose
This header defines DRM accelerator-device support hooks and default file operations. It lets accelerator drivers expose DRM-like character devices under the accel major while reusing core DRM open, ioctl, poll, read, GEM mmap, and release helpers.

## Important APIs/data structures
- `ACCEL_MAJOR` is the accelerator char-device major and `ACCEL_MAX_MINORS` caps minors.
- `DRM_ACCEL_FOPS` expands to default file operations using `accel_open`, `drm_release`, `drm_ioctl`, `drm_compat_ioctl`, `drm_poll`, `drm_read`, `noop_llseek`, `drm_gem_mmap`, and `FOP_UNSIGNED_OFFSET`.
- `DEFINE_DRM_ACCEL_FOPS(name)` creates a static `struct file_operations` with `THIS_MODULE` ownership and the default accelerator ops.
- When `CONFIG_DRM_ACCEL` is enabled, exports include `accel_minors_xa`, `accel_core_init()`, `accel_core_exit()`, `accel_set_device_instance_params()`, `accel_open()`, and `accel_debugfs_register()`.
- When disabled, core init/exit, device instance setup, and debugfs registration compile to stubs; `accel_core_init()` returns success.

## Control flow
Accelerator drivers define their `file_operations` with `DEFINE_DRM_ACCEL_FOPS()` and point `drm_driver.fops` at it. Core DRM init calls `accel_core_init()` when built, and exit calls `accel_core_exit()`. Device registration uses instance parameter setup and open/debugfs helpers when accel support is enabled.

## Dependencies
It includes `<drm/drm_file.h>` and relies on DRM file, ioctl, poll, read, GEM mmap, Linux xarray, inode/file, device, module, and Kconfig infrastructure.

## Integration points
The header connects DRM core infrastructure to accelerator-class devices, especially drivers that are not display devices but reuse DRM memory management and ioctl infrastructure. Debugfs and minor allocation integrate with DRM device registration.

## Risks
The generated file-operations structure is intentionally static per driver because it captures `THIS_MODULE`; sharing it incorrectly can break module references. Disabled accel support returns successful core init, so drivers must be conditioned on Kconfig for actual device behavior. Minor allocation limits and the accel major are global resources.

## Test/build signals
Build signals include accelerator drivers compiling with generated fops under enabled and disabled Kconfig paths. Runtime signals include accel core initialization, minor allocation in `accel_minors_xa`, successful device open through `accel_open()`, working DRM ioctl/GEM mmap paths, and debugfs registration when enabled.
