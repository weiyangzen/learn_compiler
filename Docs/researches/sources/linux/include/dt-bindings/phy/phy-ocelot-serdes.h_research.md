# Research: sources/linux/include/dt-bindings/phy/phy-ocelot-serdes.h

## Purpose
Defines Ocelot SERDES lane index helper macros.

## Important APIs/Data Structures
The header provides `SERDES1G(x)`, `SERDES6G(x)`, maximum constants for both lane families, and `SERDES_MAX`.

## Control Flow
DTS lane specifiers use these macros; the Ocelot SERDES driver maps the numeric lane ID to a 1G or 6G SERDES block.

## Dependencies
Self-contained; values reflect the Microsemi Ocelot SERDES lane numbering scheme.

## Integration Points
Integrated by Ocelot Ethernet/PHY device-tree descriptions and port-to-lane routing.

## Risks
The macros do not validate the `x` argument. Out-of-range lane IDs can pass preprocessing and fail later in schema or driver validation.

## Test/Build Signals
Signals include dtbs_check range validation, SERDES probe success, and Ethernet ports binding to the intended lane type.
