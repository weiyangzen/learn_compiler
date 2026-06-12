# Research: sources/linux/include/linux/phy/phy-hdmi.h

## Purpose
`phy-hdmi.h` defines HDMI-specific generic PHY configuration data for TMDS and Fixed Rate Link operation.

## Important APIs/Data Structures
- `enum phy_hdmi_mode` distinguishes `PHY_HDMI_MODE_TMDS` and `PHY_HDMI_MODE_FRL`.
- `struct phy_configure_opts_hdmi` carries bits per color channel and a union of TMDS character rate or FRL rate-per-lane and lane count.

## Control Flow
Display drivers prepare HDMI PHY options for the selected signaling mode and pass them through generic PHY configuration. The provider interprets the union based on the mode used by the caller or surrounding driver state.

## Dependencies
The header depends on `linux/types.h`. It is pulled into `linux/phy/phy.h` as part of the generic PHY configuration union.

## Integration Points
It connects HDMI bridge/controller drivers with PHY drivers that need clock-rate, color-depth, and FRL lane/rate parameters.

## Risks
The structure does not store `enum phy_hdmi_mode` itself, so producer and consumer must agree out of band which union member is valid. Using the wrong union branch can misprogram a high-speed PHY.

## Test/Build Signals
Build signals include HDMI PHY and DRM bridge users. Runtime signals include TMDS modes across color depths and FRL modes across negotiated rates and lane counts.
