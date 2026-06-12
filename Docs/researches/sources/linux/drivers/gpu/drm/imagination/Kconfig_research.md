# Research: sources/linux/drivers/gpu/drm/imagination/Kconfig

## Purpose
This Kconfig file defines build-time configuration for the Imagination PowerVR DRM driver and its KUnit tests.

## Important APIs/data structures
`config DRM_POWERVR` is a tristate driver option for PowerVR Series 6 and later / IMG GPUs. It depends on 64-bit ARM64 or 64-bit RISC-V, DRM, MMU, PM, and the optional power sequencing symbol expression. It selects DRM execution, GEM shmem, scheduler, GPUVM, and firmware loader support. `config DRM_POWERVR_KUNIT_TEST` controls KUnit tests.

## Control flow
There is no runtime flow. Kconfig resolution controls whether `powervr.o` and optional test objects are built.

## Dependencies
The driver is constrained to supported 64-bit architectures and DRM/MMU/PM environments, and selects helper subsystems needed by the source files.

## Integration points
The selected symbol is consumed by the local Makefile and by conditional code such as debug/test support elsewhere in the driver.

## Risks
Dependency mistakes can expose the driver on unsupported architectures or omit required helper subsystems. The `POWER_SEQUENCING || !POWER_SEQUENCING` expression intentionally allows either state but documents awareness of that subsystem.

## Test/build signals
Build matrix signals include `DRM_POWERVR=m/y`, `DRM_POWERVR_KUNIT_TEST=m/y`, and allnoconfig/allmodconfig coverage on ARM64 and 64-bit RISC-V.
