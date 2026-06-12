# Research: sources/linux/drivers/gpu/drm/v3d/Kconfig

## Purpose
Declares the Broadcom V3D DRM driver configuration symbol.

## Important APIs and Data Structures
Defines `DRM_V3D` as a tristate named `Broadcom V3D 3.x and newer`. It selects DRM scheduler and GEM shmem helper support.

## Control Flow
The option is visible when a supported Broadcom architecture or compile-test is active, DRM is enabled, common clocks are present, and MMU support exists. Enabling it triggers the local Makefile build of `v3d.o`.

## Dependencies
Requires `ARCH_BCM || ARCH_BRCMSTB || ARCH_BCM2835 || COMPILE_TEST`, `DRM`, `COMMON_CLK`, and `MMU`; selects `DRM_SCHED` and `DRM_GEM_SHMEM_HELPER`.

## Integration Points
Controls all V3D source files in this subset through the local Makefile.

## Risks
Missing scheduler or shmem helper support would break the C driver, so selections must remain aligned with implementation.

## Test and Build Signals
Signals include Kconfig visibility under dependency combinations and successful V3D object build.
