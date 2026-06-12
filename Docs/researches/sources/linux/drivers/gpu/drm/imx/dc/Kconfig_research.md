# Research: sources/linux/drivers/gpu/drm/imx/dc/Kconfig

## Purpose
This Kconfig file defines the `DRM_IMX8_DC` option for the Freescale/NXP i.MX8 Display Controller DRM driver.

## Important APIs/Data Structures
- `config DRM_IMX8_DC` as a tristate option.
- Dependencies: DRM, COMMON_CLK, OF, and either ARCH_MXC or COMPILE_TEST.
- Selects DRM client selection, GEM DMA helper, KMS helper, display helper, bridge connector, generic IRQ chip, REGMAP, and REGMAP_MMIO.

## Control Flow
When the option is enabled, Kconfig selects helper infrastructure needed by the DC driver and allows `dc/Makefile` to build `imx8-dc-drm.o`.

## Dependencies
- DRM core, common clock framework, device tree, and i.MX architecture or compile-test coverage.
- Helper subsystems selected here are used by the DC source files.

## Integration Points
- Enables the platform driver registered by `dc-drv.c`.
- The selected generic IRQ chip and regmap helpers support `dc-ic.c` and register-programming subdevices.

## Risks
- Missing `select` entries can surface as compile failures in helper users.
- Broad helper selection increases build surface; dependency changes in DRM helpers may require updates here.

## Test/Build Signals
- `CONFIG_DRM_IMX8_DC=m/y` should build `imx8-dc-drm.o`.
- COMPILE_TEST coverage can validate non-i.MX builds.
