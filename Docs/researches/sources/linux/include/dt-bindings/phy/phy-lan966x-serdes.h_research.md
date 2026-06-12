# Research: sources/linux/include/dt-bindings/phy/phy-lan966x-serdes.h

## Purpose
Defines LAN966x SERDES lane index helper macros for CU, SERDES6G, and RGMII blocks.

## Important APIs/Data Structures
The header provides range-building macros `CU(x)`, `SERDES6G(x)`, `RGMII(x)`, maximum constants for each range, and `SERDES_MAX`.

## Control Flow
DTS lane IDs are created with these macros; the LAN966x SERDES driver decodes the integer into the appropriate hardware lane family.

## Dependencies
Self-contained; depends on LAN966x lane numbering layout.

## Integration Points
Used by LAN966x PHY and Ethernet port descriptions that reference specific SERDES or RGMII lanes.

## Risks
The macros intentionally create adjacent numeric ranges. Supplying an out-of-range index can still become an integer but not a valid lane.

## Test/Build Signals
Signals include DT validation where schemas constrain lane IDs, SERDES lane probe success, and Ethernet ports using the expected physical lane.
