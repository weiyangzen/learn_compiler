# Research: sources/linux/include/linux/phy/phy-lvds.h

## Purpose
`phy-lvds.h` defines LVDS-specific configuration options for generic PHY providers.

## Important APIs/Data Structures
- `struct phy_configure_opts_lvds` carries bits per lane per differential clock cycle, differential clock rate, active lane count, and a boolean indicating slave participation in a dual-link arrangement.

## Control Flow
An LVDS display consumer fills the options and calls generic PHY validation/configuration. The PHY provider uses the clock, lane, and master/slave role fields to program serializers or lane routing.

## Dependencies
The file relies on standard kernel boolean and integer types through includers, and is included by `linux/phy/phy.h`.

## Integration Points
It integrates LVDS display encoders or bridges with reusable generic PHY drivers, especially for SoCs with display PHYs that support single-link and dual-link modes.

## Risks
The header does not enforce lane counts or clock ranges. Mislabeling `is_slave` can break dual-link ordering or cause both PHYs to drive the same role.

## Test/Build Signals
Build signals include generic PHY users for LVDS displays. Runtime signals include stable pixel output for single-link and dual-link LVDS modes at supported differential clock rates.
