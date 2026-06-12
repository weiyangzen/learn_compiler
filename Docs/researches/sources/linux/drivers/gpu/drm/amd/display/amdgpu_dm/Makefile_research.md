# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/Makefile

## Purpose

This Makefile contributes AMDGPU Display Manager object files to the AMD display build when DC support is enabled. It lists core DM objects, conditionally includes FPU and debugfs support, adds HDCP, and appends the resulting paths to `AMD_DISPLAY_FILES`.

## Important APIs and Data Structures

- The main body is gated by `ifneq ($(CONFIG_DRM_AMD_DC),)`.
- `AMDGPUDM` lists Display Manager objects: core DM, plane, CRTC, IRQ, MST, color, services, helpers, PP/SMU, PSR, replay, quirks, writeback, colorop, and ISM.
- `dc_fpu.o` is added when `CONFIG_DRM_AMD_DC_FP` is set.
- `amdgpu_dm_hdcp.o` is always added inside the DC-enabled block.
- `amdgpu_dm_crc.o` and `amdgpu_dm_debugfs.o` are added when `CONFIG_DEBUG_FS` is set.
- `subdir-ccflags-y += -I$(FULL_AMD_DISPLAY_PATH)/dc` adds the DC include root for DM sources.
- `AMDGPU_DM` prefixes objects with `$(AMDDALPATH)/amdgpu_dm/`, and `AMD_DISPLAY_FILES += $(AMDGPU_DM)` exports them to the aggregate display build.

## Control Flow

Kbuild includes this Makefile from the display aggregate Makefile. If DC is disabled, it contributes no objects. If DC is enabled, it builds the DM object list, applies optional FPU/debugfs additions, prefixes paths, and appends them to `AMD_DISPLAY_FILES`.

## Dependencies

The Makefile depends on `CONFIG_DRM_AMD_DC`, `CONFIG_DRM_AMD_DC_FP`, `CONFIG_DEBUG_FS`, `AMDDALPATH`, and `FULL_AMD_DISPLAY_PATH`. The object list assumes matching C files exist in `amdgpu_dm/` and that DC headers are available through the added include path plus the aggregate display include paths.

## Integration Points

This file bridges the AMD display aggregate build and the DRM-facing Display Manager implementation. Kconfig symbols from `display/Kconfig` determine which DM features compile. The resulting `AMD_DISPLAY_FILES` entries are linked into the AMDGPU display-enabled driver.

## Risks

Feature objects must stay synchronized with Kconfig dependencies. FPU-sensitive code is isolated behind `CONFIG_DRM_AMD_DC_FP`; adding FPU usage elsewhere could violate kernel FPU rules. Debugfs objects depend on `CONFIG_DEBUG_FS`; references from non-debugfs objects must remain guarded.

## Test and Build Signals

Build matrix signals include DC disabled contributing no DM objects, DC enabled compiling the full core list, DC FP adding `dc_fpu.o`, and DEBUG_FS adding CRC/debugfs objects. Link success confirms no unguarded references to omitted optional objects.
