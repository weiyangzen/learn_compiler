# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_drv.h

## Purpose
This private driver header exposes the core AMDGPU DRM driver identity and a small set of entry points needed across compilation units. It keeps global driver names and IOCTL prototypes consistent between the PCI/KMS driver and compatibility or partitioning code.

## Important APIs and Data Structures
The file defines `DRIVER_AUTHOR`, `DRIVER_NAME`, and `DRIVER_DESC`, declares `amdgpu_partition_driver`, and prototypes `amdgpu_drm_ioctl()` plus `amdgpu_kms_compat_ioctl()`. It includes Linux firmware/platform headers and `amd_shared.h` for shared AMD ASIC definitions.

## Control Flow
There is no executable control flow. The header contributes compile-time declarations consumed by the driver registration code and file operation tables. Runtime flow reaches these declarations through the implementation in `amdgpu_drv.c` and the compat IOCTL implementation elsewhere.

## Dependencies
The header depends on DRM-facing types such as `struct drm_driver` being visible through included or prior headers, plus Linux `struct file` and shared AMD ASIC definitions. It is intentionally narrow and does not pull in the large AMDGPU device model.

## Integration Points
`DRIVER_NAME` is used for PCI/DRM naming and module identity. `amdgpu_partition_driver` is consumed by XCP/partition paths that create render-only partition devices. IOCTL prototypes align file operations between native and compat builds.

## Risks
Changing identity macros affects module/device naming, userspace expectations, debug output, and sysfs/debugfs naming. Prototype drift would break IOCTL registration or compat builds. Adding broad includes here would increase rebuild surface and risk include cycles.

## Test and Build Signals
The main signal is successful compilation of AMDGPU with and without CONFIG_COMPAT and partition/XCP support. Runtime confirmation is indirect: DRM driver name reports as `amdgpu`, native IOCTLs dispatch through `amdgpu_drm_ioctl()`, and compat IOCTL builds link when enabled.
