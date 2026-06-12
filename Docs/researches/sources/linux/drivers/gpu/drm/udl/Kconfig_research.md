# Research: sources/linux/drivers/gpu/drm/udl/Kconfig

## Purpose
Declares the `DRM_UDL` configuration option for DisplayLink USB DRM/KMS adapters.

## Important APIs and Data Structures
Defines `DRM_UDL` as a tristate with dependencies on DRM, USB, USB host-controller architecture support, and MMU. It selects DRM client selection, GEM shmem helper, and KMS helper support.

## Control Flow
When enabled, Kbuild uses the local Makefile to compile the `udl` driver object from the listed C files.

## Dependencies
Requires `DRM`, `USB`, `USB_ARCH_HAS_HCD`, and `MMU`; selects helper layers used by the UDL driver.

## Integration Points
Controls the build of `udl_drv.c`, `udl_main.c`, `udl_modeset.c`, `udl_transfer.c`, and `udl_edid.c` through the local Makefile.

## Risks
Platforms without MMU or USB HCD support cannot enable the driver. Helper selections imply the C code depends on shmem GEM and KMS helper APIs.

## Test and Build Signals
Signals include Kconfig visibility under dependency combinations and successful build as built-in or module.
