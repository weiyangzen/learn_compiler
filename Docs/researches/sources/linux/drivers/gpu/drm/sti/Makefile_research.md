# Research: sources/linux/drivers/gpu/drm/sti/Makefile

## Purpose
Defines the object composition for the STMicroelectronics STi DRM driver.

## Important APIs/data structures
Uses `sti-drm-y` to list display pipeline objects such as mixer, GDP, VID, cursor, compositor, CRTC, HDMI, DVO, AWG utilities, VTG, HDA, TVOUT, HQVDP, and core driver.

## Control flow
Kbuild links all listed objects into `sti-drm.o` when `CONFIG_DRM_STI` is enabled.

## Dependencies
Depends on the local Kconfig symbol and kernel composite-object rules.

## Integration points
Includes `sti_awg_utils.o`, making the AWG code generation helper part of the STi DRM module.

## Risks
All listed objects are compiled together; changes in helper-only code can break the whole driver build. There is no per-subcomponent Kconfig granularity in this Makefile.

## Test/build signals
Successful `CONFIG_DRM_STI` build and link of `sti-drm.o` validate this file.
