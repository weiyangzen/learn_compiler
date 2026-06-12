# Research: sources/linux/drivers/phy/lantiq/phy-lantiq-rcu-usb2.c

## Purpose
This driver controls Lantiq XWAY-family USB2 PHYs through RCU register bits. It handles variant-specific bit positions, optional analog tuning properties, PHY reset/power transitions, and provides a Generic PHY to USB controllers.

## Important APIs/Data Structures
`struct ltq_rcu_usb2_bits` describes SoC-specific bit positions for reset, power, and analog controls. `struct ltq_rcu_usb2_priv` stores regmap-like RCU access state, bit layout, and PHY instance. Match data variants include XWAY, XRX100, and XRX200 bit definitions. `ltq_rcu_usb2_phy_ops` implements init, power on, and power off.

## Control Flow
Probe selects bit layout from OF match data, parses properties in `ltq_rcu_usb2_of_parse()`, creates a PHY, and registers a simple provider. Init applies optional tuning such as disconnect threshold and TX pre-emphasis using the configured bit masks. Power-on clears powerdown and reset bits in the RCU register sequence. Power-off asserts the corresponding powerdown/reset state.

## Dependencies
The driver depends on Generic PHY, OF match data, register update helpers over the RCU block, and Lantiq/XWAY SoC register conventions. It is selected by `PHY_LANTIQ_RCU_USB2`.

## Integration Points
XWAY USB controller nodes consume this PHY via Generic PHY. Device tree compatible strings select the correct `ltq_rcu_usb2_bits` layout and optional properties tune analog behavior.

## Risks
Wrong compatible data means writes target incorrect RCU bit positions. Optional tuning properties are bitfield-limited and may silently clamp or reject invalid values depending on parse logic. The driver uses fixed register transitions without link/readiness polling, so hardware timing issues surface at the USB controller level.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_LANTIQ_RCU_USB2`. Runtime signals include correct OF match data selection, successful property parsing, and USB2 attach stability on each supported XWAY variant.
