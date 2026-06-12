# Research: sources/linux/drivers/pmdomain/imx/Kconfig

## Purpose
This Kconfig fragment declares the i.MX PM-domain driver configuration symbols. It controls availability of legacy/GPCv2 i.MX domains, i.MX8M and i.MX9 block-control providers, and the SCU firmware-backed power-domain driver.

## Important APIs/Data Structures
The relevant symbols are `IMX_GPCV2_PM_DOMAINS`, `IMX8M_BLK_CTRL`, `IMX9_BLK_CTRL`, and `IMX_SCU_PD`. `IMX_GPCV2_PM_DOMAINS` selects generic PM domains and MMIO regmap support. The block-control symbols are boolean helper symbols defaulted by SoC families and generic PM-domain support. `IMX_SCU_PD` depends on `IMX_SCU`.

## Control Flow
The menu exposes `IMX_GPCV2_PM_DOMAINS` and `IMX_SCU_PD` to users, while `IMX8M_BLK_CTRL` and `IMX9_BLK_CTRL` are selected by their default expressions. Enabling the symbols drives object selection in the neighboring Makefile.

## Dependencies
The fragment depends on architecture symbols such as `ARCH_MXC`, `SOC_IMX7D`, `SOC_IMX8M`, and `SOC_IMX9`, plus `PM`, `PM_GENERIC_DOMAINS`, `COMMON_CLK`, `REGMAP_MMIO`, `OF`, `COMPILE_TEST`, and `IMX_SCU`.

## Integration Points
The selected symbols compile `gpcv2.o`, `scu-pd.o`, `imx8m-blk-ctrl.o`, `imx8mp-blk-ctrl.o`, and `imx93-blk-ctrl.o`. Device-tree compatible strings in those drivers only bind when the corresponding object is built.

## Risks
The block-control symbols are not user-visible prompts, so a missing SoC default or dependency silently drops support. `IMX8M_BLK_CTRL` depends on `COMMON_CLK`; configurations without common clock support cannot build i.MX8M block controllers even if generic domains are enabled. `IMX9_BLK_CTRL` depends only on generic PM domains in this fragment, so other implicit requirements must be satisfied by driver includes and selected platform symbols.

## Test/Build Signals
Kconfig coverage should include native i.MX7D, i.MX8M, i.MX9, SCU-enabled, and `COMPILE_TEST && OF` builds. Verify that each enabled symbol produces the expected object from the Makefile and that disabling `PM` or `PM_GENERIC_DOMAINS` removes dependent block-control support.
