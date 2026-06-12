# Research: sources/linux/drivers/pmdomain/imx/Makefile

## Purpose
This Makefile maps i.MX PM-domain Kconfig symbols to the driver objects compiled in the i.MX pmdomain directory.

## Important APIs/Data Structures
The object rules are `gpc.o` for `CONFIG_HAVE_IMX_GPC`, `gpcv2.o` for `CONFIG_IMX_GPCV2_PM_DOMAINS`, `scu-pd.o` for `CONFIG_IMX_SCU_PD`, both `imx8m-blk-ctrl.o` and `imx8mp-blk-ctrl.o` for `CONFIG_IMX8M_BLK_CTRL`, `imx93-pd.o` for `CONFIG_SOC_IMX9`, and `imx93-blk-ctrl.o` for `CONFIG_IMX9_BLK_CTRL`.

## Control Flow
Kbuild evaluates each `obj-$()` assignment and adds the matching object to the built-in or module target according to the symbol value. All listed i.MX PM-domain drivers are built directly as individual compilation units rather than as a composite object.

## Dependencies
The file depends on Kconfig symbols defined in the i.MX PM-domain Kconfig and broader architecture Kconfig. Source-level dependencies include generic PM domains, regmap, clocks, runtime PM, and firmware interfaces, but this Makefile only expresses symbol-to-object selection.

## Integration Points
This Makefile is the build bridge between platform configuration and the driver implementations in `gpc.c`, `gpcv2.c`, i.MX block-control files, `imx93-pd.c`, and `scu-pd.c`.

## Risks
`CONFIG_IMX8M_BLK_CTRL` builds both the generic i.MX8M block-control driver and the i.MX8MP HSIO/HDMI-specific block-control driver, so symbol naming does not imply a single object. `imx93-pd.o` is keyed directly to `CONFIG_SOC_IMX9`, while `imx93-blk-ctrl.o` uses `CONFIG_IMX9_BLK_CTRL`; mismatched platform configuration can include one without the other.

## Test/Build Signals
Use `make V=1` or Kbuild object listings for configurations enabling `HAVE_IMX_GPC`, `IMX_GPCV2_PM_DOMAINS`, `IMX8M_BLK_CTRL`, `SOC_IMX9`, `IMX9_BLK_CTRL`, and `IMX_SCU_PD`. Confirm that each object compiles only when its controlling symbol is active.
