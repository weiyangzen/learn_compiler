# Research: sources/linux/include/media/mipi-csi2.h

## Purpose
Provides symbolic MIPI CSI-2 packet data type values for short packets, long packets, pixel formats, and user-defined types.

## Important APIs/Data Structures
- MIPI_CSI2_DT_FS/FE/LS/LE and MIPI_CSI2_DT_GENERIC_SHORT(n) define short packet data types.
- MIPI_CSI2_DT_NULL/BLANKING/EMBEDDED_8B/GENERIC_LONG(n) define long non-image data types.
- YUV, RGB, and RAW data type macros define common image payload encodings.
- MIPI_CSI2_DT_USER_DEFINED(n) covers user-defined DT values 0..7.

## Control Flow
CSI-2 transmitter/receiver drivers compare or program data type fields with these constants during format negotiation and packet filtering.

## Dependencies
- No direct includes.

## Integration Points
- Used by sensor, bridge, and CSI receiver drivers that configure MIPI CSI-2 virtual-channel/data-type routing.

## Risks
- Parameterized macros assume valid ranges and do not clamp n.
- RAW24/RAW28 and user-defined values require receiver support beyond the symbolic constant.

## Test/Build Signals
Compile CSI-2 drivers and validate DT programming for negotiated media-bus formats, embedded data, and user-defined streams.
