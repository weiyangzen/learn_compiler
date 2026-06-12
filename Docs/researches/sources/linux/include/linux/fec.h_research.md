# Research: sources/linux/include/linux/fec.h

## Purpose
This header defines platform data for Freescale/NXP FEC Ethernet controllers.

## Important APIs/Data Structures
`struct fec_platform_data` carries the PHY interface mode through `phy_interface_t phy`.

## Control Flow
The header contains no executable logic. Board or platform code fills the structure so the FEC driver can configure the MAC/PHY interface during probe.

## Dependencies
It includes `linux/phy.h` for `phy_interface_t`.

## Integration Points
The integration point is FEC Ethernet driver probe/configuration on systems that still use platform data rather than device tree or firmware descriptions.

## Risks
An incorrect PHY mode can prevent link negotiation or produce packet errors at runtime.

## Test/Build Signals
Build signals are FEC driver/platform builds. Runtime signals are successful Ethernet probe, PHY attach, link-up, and packet traffic on configured boards.
