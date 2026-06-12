# Research: sources/linux/include/linux/phy/phy-dp.h

## Purpose
`phy-dp.h` defines the generic PHY configuration payload for DisplayPort and embedded DisplayPort PHYs.

## Important APIs/Data Structures
- `PHY_SUBMODE_DP` and `PHY_SUBMODE_EDP` distinguish DisplayPort and eDP submodes.
- `struct phy_configure_opts_dp` carries link rate, lane count, per-lane voltage swing, per-lane pre-emphasis, spread-spectrum clocking, and bit flags telling the provider which groups to reconfigure.

## Control Flow
Display drivers fill `struct phy_configure_opts_dp`, set the relevant `set_rate`, `set_lanes`, or `set_voltages` bits, and pass it through the generic `phy_configure()` path. PHY providers validate and apply only the requested fields.

## Dependencies
The file depends on `linux/types.h` for fixed-width integer types. It is included by the generic PHY header through `union phy_configure_opts`.

## Integration Points
It integrates DRM/DisplayPort link training with PHY providers. It lets display drivers request rate, lane, voltage swing, pre-emphasis, and SSC changes without depending on vendor-specific PHY structures.

## Risks
The header documents allowed rates and lane counts but does not enforce them. Providers must validate values, especially array entries for only active lanes. Consumers must set update flags correctly or the provider may ignore fields.

## Test/Build Signals
Build signals include generic PHY and DRM DisplayPort users. Runtime signals include successful DP/eDP link training across supported rates, lane counts, SSC settings, and voltage/pre-emphasis adjustments.
