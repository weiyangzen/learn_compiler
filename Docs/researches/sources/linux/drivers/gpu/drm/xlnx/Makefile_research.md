# Research: sources/linux/drivers/gpu/drm/xlnx/Makefile

## Purpose
Defines the object composition for the ZynqMP DisplayPort Subsystem DRM module.

## Important APIs/Data Structures
The `zynqmp-dpsub-y` composite includes display controller, platform subsystem, DisplayPort controller, and KMS objects. `zynqmp-dpsub-$(CONFIG_DRM_ZYNQMP_DPSUB_AUDIO)` conditionally includes the audio object.

## Control Flow
There is no runtime control flow. Kernel build logic links the listed objects when `CONFIG_DRM_ZYNQMP_DPSUB` is enabled and adds audio only when configured.

## Dependencies
The Makefile depends on the Kconfig symbols from the same directory. The object list reflects source-level dependencies where the platform driver calls DP, display, KMS, and optional audio initialization.

## Integration Points
This is the build integration for the Xilinx DRM driver inside the DRM subtree. It creates the single module that registers the `zynqmp-dpsub` platform driver.

## Risks
Removing an object would break subsystem probe or unresolved symbols. Adding audio without the Kconfig guard would create sound-core dependency issues.

## Test/Build Signals
Kernel build with `CONFIG_DRM_ZYNQMP_DPSUB` validates the core object list; enabling `CONFIG_DRM_ZYNQMP_DPSUB_AUDIO` validates the optional audio link path.
