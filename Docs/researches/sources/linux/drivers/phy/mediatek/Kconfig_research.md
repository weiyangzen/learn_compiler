# Research: sources/linux/drivers/phy/mediatek/Kconfig

## Purpose
- Defines the Kconfig switches for MediaTek PHY drivers under `drivers/phy/mediatek`.
- Groups build-time options for PCIe, XFI T-PHY, T-PHY, UFS, XS-PHY, HDMI, MIPI CSI, MIPI DSI, and DisplayPort PHY support.

## Important APIs/Data Structures
- `config PHY_MTK_PCIE`, `PHY_MTK_HDMI`, `PHY_MTK_MIPI_CSI_0_5`, `PHY_MTK_MIPI_DSI`, and `PHY_MTK_DP` correspond to files in this work item.
- Most entries are `tristate`, depend on `ARCH_MEDIATEK || COMPILE_TEST`, and select `GENERIC_PHY`.
- HDMI and MIPI DSI additionally depend on `COMMON_CLK`; HDMI depends on `REGULATOR`.

## Control Flow
- Kconfig has declarative dependency flow: a symbol becomes visible only when architecture, OF, I/O, clock, or regulator prerequisites are met.
- Enabling a symbol controls the Makefile object selection for the matching driver.

## Dependencies
- Relies on Linux Kconfig syntax and upstream subsystem symbols such as `OF`, `OF_ADDRESS`, `HAS_IOMEM`, `COMMON_CLK`, `REGULATOR`, and `GENERIC_PHY`.

## Integration Points
- The sibling Makefile consumes these symbols through `obj-$(CONFIG_...)`.
- Driver help text describes the intended hardware block and module name for user-visible configuration.

## Risks
- Missing dependency declarations can produce build failures under `COMPILE_TEST`.
- Overly broad symbols can expose drivers without required firmware-node or subsystem support.

## Test/Build Signals
- `make menuconfig` visibility and `make olddefconfig` dependency resolution are primary signals.
- Build verification is compiling each selected `CONFIG_PHY_MTK_*` as built-in and module where supported.
