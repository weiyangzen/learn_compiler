# Research: sources/linux/drivers/phy/freescale/Kconfig

## Purpose

This Kconfig file defines Freescale/NXP PHY driver options for i.MX8 and Layerscape platforms. It controls USB3, LVDS, MIPI DPHY, PCIe, HSIO, HDMI, and Lynx 28G SerDes PHY driver visibility and dependencies.

## Important APIs and Data Structures

- The main i.MX8 block is gated by `if (ARCH_MXC && ARM64) || COMPILE_TEST`.
- `PHY_FSL_IMX8MQ_USB`, `PHY_MIXEL_LVDS_PHY`, `PHY_MIXEL_MIPI_DPHY`, `PHY_FSL_IMX8M_PCIE`, `PHY_FSL_IMX8QM_HSIO`, and `PHY_FSL_SAMSUNG_HDMI_PHY` are tristate driver symbols.
- `PHY_FSL_LYNX_28G` is outside the i.MX8 conditional and depends on `ARCH_LAYERSCAPE || COMPILE_TEST`.
- Most entries select `GENERIC_PHY`; Mixel MIPI additionally selects `GENERIC_PHY_MIPI_DPHY`; Mixel LVDS and MIPI select `REGMAP_MMIO`.

## Control Flow

Kconfig exposes the i.MX8 options when the SoC architecture condition or compile-test condition is met. Selected symbols flow into the Freescale Makefile, where each symbol controls one object file.

## Dependencies

The i.MX8 PHY drivers generally require OF and `HAS_IOMEM`. The USB3 driver also depends on `TYPEC || TYPEC=n`, allowing builds when Type-C is enabled or absent. HDMI requires `COMMON_CLK`. Lynx 28G requires OF and Layerscape or compile-test.

## Integration Points

The two source files in this work item map to:

- `PHY_MIXEL_MIPI_DPHY` -> `phy-fsl-imx8-mipi-dphy.o`
- `PHY_FSL_IMX8M_PCIE` -> `phy-fsl-imx8m-pcie.o`

The selected generic PHY options are required by their runtime `devm_phy_create()` and OF PHY provider registration.

## Risks

Because multiple drivers are hidden behind the architecture conditional, cross-platform build coverage depends on `COMPILE_TEST`. Symbol drift between this Kconfig file and the Makefile would remove a driver from builds. Missing `REGMAP_MMIO` selection for the Mixel DPHY would break its MMIO regmap use.

## Test and Build Signals

Build tests should enable `PHY_MIXEL_MIPI_DPHY=m` and `PHY_FSL_IMX8M_PCIE=m` under `COMPILE_TEST=y`, `OF=y`, and `HAS_IOMEM=y` to verify module builds. Platform defconfigs for i.MX8 should confirm expected defaults and visibility.
