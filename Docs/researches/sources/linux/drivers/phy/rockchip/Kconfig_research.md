# Research: sources/linux/drivers/phy/rockchip/Kconfig

## Purpose

This Kconfig file defines the selectable Rockchip PHY driver options. It gates which Rockchip PHY drivers are buildable, declares architecture and subsystem dependencies, and selects common PHY support needed by the source files in this directory.

## Important APIs/Data Structures

The file contains Kconfig `config` entries rather than C APIs. Important symbols include `PHY_ROCKCHIP_DP`, `PHY_ROCKCHIP_DPHY_RX0`, `PHY_ROCKCHIP_EMMC`, `PHY_ROCKCHIP_INNO_HDMI`, `PHY_ROCKCHIP_INNO_USB2`, `PHY_ROCKCHIP_INNO_CSIDPHY`, `PHY_ROCKCHIP_INNO_DSIDPHY`, and other Rockchip PHY options outside this work item.

Most options are `tristate`, allowing built-in, module, or disabled builds. Common selected symbols include `GENERIC_PHY`, `GENERIC_PHY_MIPI_DPHY`, `USB_COMMON`, `EXTCON`, `MFD_SYSCON`, `RESET_CONTROLLER`, and `RATIONAL`, depending on the driver.

## Control Flow

There is no runtime control flow. Kconfig evaluation checks dependencies such as `ARCH_ROCKCHIP`, `COMPILE_TEST`, `OF`, `COMMON_CLK`, `HAS_IOMEM`, `USB_SUPPORT`, and `TYPEC`. If dependencies are met and a symbol is enabled, the Makefile can compile the corresponding object.

## Dependencies

The listed drivers are mostly limited to Rockchip platforms, with selected drivers also allowing `COMPILE_TEST`. Display, MIPI, USB, PCIe, Type-C, and combo PHY drivers each declare only their direct framework dependencies here; hardware description and runtime resources are handled by their C files.

## Integration Points

This file integrates with `sources/linux/drivers/phy/rockchip/Makefile`, where `obj-$(CONFIG_...)` lines map enabled symbols to object files. It also integrates with kernel configuration tools, module build selection, and dependency propagation for generic PHY and MIPI D-PHY helpers.

## Risks

Missing dependencies can produce build failures under `COMPILE_TEST` or unusual architecture combinations. Overly strict dependencies can hide drivers from valid compile-test coverage. Selecting too many helper symbols can enlarge configurations unexpectedly, while omitting selected framework symbols would require users to know hidden dependencies manually.

## Test/Build Signals

Build validation should exercise `allyesconfig`, `allmodconfig`, Rockchip defconfig-style builds, and `COMPILE_TEST` where permitted. Expected signals are that each enabled symbol causes its matching object in the Makefile to build and that module names in help text match actual generated module object names.
