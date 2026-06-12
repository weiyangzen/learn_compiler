# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/Makefile

## Purpose
This Makefile builds the A83T MIPI CSI-2 receiver and integrated D-PHY driver.

## Important APIs/Data Structures
`sun8i-a83t-mipi-csi2-y` aggregates `sun8i_a83t_mipi_csi2.o` and `sun8i_a83t_dphy.o`. `obj-$(CONFIG_VIDEO_SUN8I_A83T_MIPI_CSI2)` selects the composite object.

## Control Flow
When the Kconfig symbol is enabled, Kbuild compiles and links the receiver and D-PHY files together.

## Dependencies
It depends on shared declarations in `sun8i_a83t_mipi_csi2.h`, D-PHY declarations in `sun8i_a83t_dphy.h`, and register macros in `sun8i_a83t_mipi_csi2_reg.h`.

## Integration Points
The linked object registers one platform driver that also exposes a PHY provider used by its own stream-on path.

## Risks
Omitting the D-PHY object breaks `sun8i_a83t_dphy_register`. Omitting the receiver object leaves the PHY code unused.

## Test/Build Signals
Successful link of `sun8i-a83t-mipi-csi2.o` under the config symbol is the main signal.
