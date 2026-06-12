# Research: sources/linux/drivers/gpu/drm/vc4/Makefile

## Purpose
Lists the VC4 driver object files, optional KUnit test objects, optional debugfs object, and final driver aggregate.

## Important APIs/Data Structures
- `vc4-y` includes core BO, CRTC, KMS, HDMI, HVS, IRQ, V3D, validation, and trace objects.
- `vc4-$(CONFIG_DRM_VC4_KUNIT_TEST)` adds mock and PV muxing test objects.
- `vc4-$(CONFIG_DEBUG_FS)` adds debugfs support.

## Control Flow
- Kbuild links selected objects into `vc4.o` when `CONFIG_DRM_VC4` is enabled.

## Dependencies
- Depends on Kbuild config symbols from the VC4 Kconfig file.

## Integration Points
- Includes `vc4_bo.o`, so BO management is always part of the core driver, and conditionally includes the mock/test files in this work item.

## Risks
- The comment requests sorted build lists; unsorted or missing entries can complicate maintenance or break optional test builds.

## Test/Build Signals
- Build signal is a complete `vc4` module/object with optional KUnit suites when configured.
