# Research: sources/linux/drivers/phy/mediatek/Makefile

## Purpose
- Maps MediaTek PHY Kconfig symbols to object files.
- Defines composite objects for the HDMI PHY driver and MIPI DSI TX driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_PHY_MTK_DP) += phy-mtk-dp.o` and `obj-$(CONFIG_PHY_MTK_PCIE) += phy-mtk-pcie.o` build standalone drivers.
- `phy-mtk-hdmi-drv-y` combines `phy-mtk-hdmi.o`, `phy-mtk-hdmi-mt2701.o`, `phy-mtk-hdmi-mt8173.o`, and `phy-mtk-hdmi-mt8195.o`.
- `phy-mtk-mipi-dsi-drv-y` combines the common DSI core with MT8173 and MT8183 implementations.

## Control Flow
- Kbuild expands `obj-$(CONFIG_...)` entries according to the final configuration.
- Composite `*-y` variables are linked into one driver object before being included through the controlling `obj-*` line.

## Dependencies
- Depends on Kbuild conventions and the Kconfig symbols declared in the same directory.
- Composite drivers depend on exported globals from their SoC-specific object files.

## Integration Points
- Connects `CONFIG_PHY_MTK_HDMI` to all HDMI SoC implementations used by the common probe match table.
- Connects `CONFIG_PHY_MTK_MIPI_DSI` to common MIPI TX code and SoC-specific PLL/signal callbacks.

## Risks
- Adding a new compatible to a common driver requires adding its object here; otherwise references to its config data will fail to link.
- Removing an object from a composite driver can break extern declarations in shared headers.

## Test/Build Signals
- Build signal is successful Kbuild linking for each enabled `CONFIG_PHY_MTK_*` option.
- Module names follow the composite object names for HDMI and DSI, and direct object names for standalone drivers.
