# Research: sources/linux/drivers/gpu/drm/fsl-dcu/Makefile

## Purpose
`Makefile` defines the object composition for the Freescale DCU DRM driver module.

## Important APIs and Data Structures
- `fsl-dcu-drm-y` lists the objects linked into the driver: core driver, KMS, RGB connector, plane, CRTC, and TCON support.
- `obj-$(CONFIG_DRM_FSL_DCU) += fsl-dcu-drm.o` ties the composite object to the Kconfig option.

## Control Flow
The file has build-system flow only. Kbuild expands the object list when `CONFIG_DRM_FSL_DCU` is enabled and links the listed objects into one built-in object or loadable module.

## Dependencies
The object list assumes the corresponding `.c` files exist in the same directory and that `CONFIG_DRM_FSL_DCU` is defined by the directory Kconfig.

## Integration Points
It integrates this driver directory into the Linux DRM build. `fsl_dcu_drm_crtc.o` is the CRTC object researched in this batch and links with the plane, KMS, RGB, TCON, and driver-core objects.

## Risks
Missing an object from `fsl-dcu-drm-y` can produce unresolved symbols or incomplete runtime initialization. Adding objects without matching Kconfig dependencies can break configurations where helper subsystems are unavailable.

## Test and Build Signals
Build with `CONFIG_DRM_FSL_DCU=y` and `CONFIG_DRM_FSL_DCU=m`; verify `fsl-dcu-drm.o` links all listed objects and the module loads on matching hardware.
