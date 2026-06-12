# Research: sources/linux/drivers/phy/socionext/phy-uniphier-usb2.c

## Purpose
This driver exposes UniPhier USB2 PHY instances that are configured through parent syscon registers rather than per-PHY MMIO. It supports Pro4 and LD11 register-value tables and optional VBUS control.

## Important APIs/Data Structures
`struct uniphier_u2phy_param` stores one syscon offset/value pair. `struct uniphier_u2phy_soc_data` stores two such configuration writes per PHY index. `struct uniphier_u2phy_priv` stores the shared regmap, one `struct phy`, optional VBUS regulator, selected table entry, and linked-list pointer for xlate lookup.

## Control Flow
Probe obtains match data, counts table entries until the sentinel, resolves the parent node to a syscon regmap, then iterates child nodes. Each child gets a PHY, optional VBUS regulator, and a `reg` index into the SoC table. The custom xlate routine matches the consumer phandle node against child PHY nodes. Init writes the two configured syscon values; power-on/off toggles optional VBUS.

## Dependencies
The driver uses generic PHY, OF child iteration, syscon/regmap, and regulator APIs. It depends on child-node `reg` values lining up with the static SoC table.

## Integration Points
USB controller nodes consume child PHY nodes by phandle. The parent syscon node supplies register access, while compatibles choose Pro4 or LD11 configuration arrays.

## Risks
The probe stores `dev_set_drvdata(dev, priv)` after child iteration, but `priv` is the last allocated child while the linked list head is in `next`; if the final assignment is wrong for multi-child order, xlate coverage may be incomplete. Missing or out-of-range `reg` values leave a PHY with no configuration and only a warning.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_UNIPHIER_USB2`. Runtime validation should check provider xlate for every child PHY, syscon writes during `.init`, and VBUS regulator behavior under host/device controller power transitions.
