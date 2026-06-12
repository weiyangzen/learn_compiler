# Research: sources/linux/drivers/gpu/drm/radeon/radeon_drv.h

## Purpose
`radeon_drv.h` is the private driver header for top-level Radeon KMS entry points and metadata. It centralizes the driver name/description, legacy DRM interface version constants, KMS load/open/close prototypes, ioctl wrapper declaration, and ATPX/switcheroo function declarations or stubs.

## Important APIs and Data Structures
- Driver metadata macros: `DRIVER_AUTHOR`, `DRIVER_NAME`, and `DRIVER_DESC`.
- Legacy interface version macros: `DRIVER_MAJOR`, `DRIVER_MINOR`, and `DRIVER_PATCHLEVEL`.
- KMS entry prototypes: `radeon_driver_load_kms()`, `radeon_driver_unload_kms()`, `radeon_driver_open_kms()`, and `radeon_driver_postclose_kms()`.
- Userspace file ioctl wrapper: `radeon_drm_ioctl()`.
- ATPX declarations are real under `CONFIG_VGA_SWITCHEROO` and inline no-op/false stubs otherwise.

## Control Flow
The header has no executable flow except inline switcheroo stubs for builds without `CONFIG_VGA_SWITCHEROO`. Those stubs make callers unconditional while compiling out hybrid-GPU support.

## Dependencies
It includes Linux firmware and platform-device headers and `radeon_family.h`. It depends on DRM types (`struct drm_device`, `struct drm_file`) being visible through included or prior headers in consuming files.

## Integration Points
`radeon_drv.c` uses this header for metadata and KMS prototypes. `radeon_device.c` and other files depend on the ATPX helper declarations/stubs when checking PX power-control capability. `radeon_family.h` included here ties PCI driver-data flags to chip-family handling.

## Risks
Version constants and metadata are ABI-facing or user-visible, so accidental changes can misrepresent driver compatibility. Conditional ATPX stubs must match the real function signatures; divergence would create build-only failures in one configuration. Because many prototypes depend on DRM forward declarations from the include environment, include-order changes can expose missing type declarations.

## Test and Build Signals
Build coverage should include both switcheroo and non-switcheroo configurations. Compile-time signals are the main validation: no missing prototypes, no conflicting ATPX declarations, and consistent use of driver metadata in module/DRM registration.
