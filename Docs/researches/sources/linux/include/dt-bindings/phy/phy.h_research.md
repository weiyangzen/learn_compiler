# Research: sources/linux/include/dt-bindings/phy/phy.h

## Purpose
Provides generic PHY type and polarity constants for PHY framework bindings.

## Important APIs/Data Structures
The public constants identify PHY types including SATA, PCIe, USB2, USB3, UFS, DisplayPort, XPCS, SGMII, QSGMII, DPHY, CPHY, USXGMII, and XAUI, plus polarity values normal, invert, and auto.

## Control Flow
DTS PHY specifiers or properties use these values; generic PHY providers and consumers interpret them to select protocol type or lane polarity behavior.

## Dependencies
Self-contained; depends on the Linux generic PHY binding ABI.

## Integration Points
Used broadly by PHY providers, controller drivers, and board DTS files that describe protocol-specific PHY lanes.

## Risks
The constants are global and shared. Adding or renumbering values would affect many bindings; polarity `AUTO` is only meaningful for drivers that implement automatic detection.

## Test/Build Signals
Signals include dtbs_check, successful PHY provider/consumer matching, and correct protocol or polarity setup during link initialization.
