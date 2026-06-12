# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/sun8i_a83t_dphy.c

## Purpose
This file implements the integrated A83T MIPI D-PHY as a generic PHY provider for the CSI-2 receiver.

## Important APIs/Data Structures
Important APIs are `phy_mipi_dphy_config_validate`, generic `phy_ops`, `devm_phy_create`, `phy_set_drvdata`, and `devm_of_phy_provider_register`. Register writes use the shared CSI-2 regmap and D-PHY register macros.

## Control Flow
`configure` validates supplied MIPI D-PHY timing options. `power_on` writes reset/shutdown bits and analog tuning fields. `power_off` clears the control register. `sun8i_a83t_dphy_register` creates the PHY, stores the CSI-2 device as driver data, and registers an OF PHY provider.

## Dependencies
It depends on `struct sun8i_a83t_mipi_csi2_device` and its regmap, plus D-PHY register macros from `sun8i_a83t_dphy.h`.

## Integration Points
The receiver stream-on path calls generic PHY reset/configure/power-on functions on the PHY created here. Device-tree consumers can resolve the provider through the OF PHY framework.

## Risks
The power-on analog values are fixed and hardware-specific. `configure` validates timing but does not program timing registers, so correct operation depends on the simple analog setup being sufficient for supported links.

## Test/Build Signals
Build signals are successful generic PHY provider linkage. Runtime signals include successful PHY creation/provider registration and stable stream-on after `phy_power_on`.
