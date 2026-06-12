# Research: sources/linux/drivers/gpu/drm/imx/dcss/Kconfig

## Purpose
This Kconfig file defines the `DRM_IMX_DCSS` option for the NXP i.MX8MQ Display Controller Subsystem DRM driver.

## Important APIs/Data Structures
- `config DRM_IMX_DCSS` as a tristate option.
- Selects IRQ steering, DRM client selection, KMS/display helpers, bridge connector, GEM DMA helper, and videomode helpers.
- Depends on DRM and either ARM64 i.MX architecture support or COMPILE_TEST.

## Control Flow
When enabled, Kconfig allows `dcss/Makefile` to build the `imx-dcss` aggregate driver and selects helper infrastructure used by DCSS source files.

## Dependencies
- DRM core, architecture or compile-test context, and selected helper frameworks.
- `IMX_IRQSTEER` is required for platform interrupt routing.

## Integration Points
- Enables the platform driver in `dcss-drv.c`.
- Supports DRM bridge and KMS setup in files beyond this work item.

## Risks
- Missing selected helpers would produce compile/link failures.
- Dependency currently targets i.MX8MQ specifically, so other SoCs need separate enablement.

## Test/Build Signals
- `CONFIG_DRM_IMX_DCSS=m/y` builds `imx-dcss.o`.
- COMPILE_TEST builds validate helper dependencies off target hardware.
