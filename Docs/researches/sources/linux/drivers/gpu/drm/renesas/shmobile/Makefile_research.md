# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/Makefile

## Purpose
This Makefile maps the SH-Mobile DRM Kconfig symbol to its aggregate kernel object.

## Important APIs and Data Structures
`shmob-drm-y` consists of `shmob_drm_crtc.o`, `shmob_drm_drv.o`, `shmob_drm_kms.o`, and `shmob_drm_plane.o`. `obj-$(CONFIG_DRM_SHMOBILE)` emits the aggregate `shmob-drm.o`.

## Control Flow
There is no runtime flow. Build inclusion is entirely controlled by `CONFIG_DRM_SHMOBILE`.

## Dependencies
It depends on the Kconfig symbol and on the listed source objects compiling together. One object, `shmob_drm_plane.o`, is outside this work item but is required by the aggregate module.

## Integration Points
The CRTC and KMS files in this work item call plane helpers that are linked from `shmob_drm_plane.o`.

## Risks
Researching only the listed subset means plane behavior is not fully covered here even though the Makefile shows it as mandatory for the module.

## Test and Build Signals
Build success of `shmob-drm.o` confirms all listed objects and the unlisted plane object link together under the selected configuration.
