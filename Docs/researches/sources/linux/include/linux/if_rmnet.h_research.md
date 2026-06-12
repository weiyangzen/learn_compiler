# Research: sources/linux/include/linux/if_rmnet.h

## Purpose
This header describes Qualcomm RMNet MAP packet headers and checksum-offload metadata used by RMNet data paths.

## Important APIs/Data Structures
`struct rmnet_map_header` contains MAP flags, mux ID, and packet length. Flag macros define pad length, command packets, and next-header presence. `struct rmnet_map_dl_csum_trailer` describes downlink checksum validation metadata. `struct rmnet_map_ul_csum_header` describes uplink checksum insertion requests. `struct rmnet_map_v5_csum_header` carries v5 checksum-offload header info. Macros define checksum valid/request bits, offset masks, and MAP v5 header type.

## Control Flow
There are no functions. RMNet transmit and receive code parses or emits these packed, byte-aligned structures while walking MAP headers and optional checksum metadata.

## Dependencies
It depends on Linux fixed-width types, bit macros such as `BIT()` and `GENMASK()`, and checksum integer types available from included kernel type context.

## Integration Points
RMNet virtual network devices, modem data paths, mux/demux handling, and checksum offload code use this as their shared wire-format definition.

## Risks
The structures are aligned to one byte and represent on-wire data; padding, endian conversion, and offset masks must be handled exactly. Misinterpreting pad length or next-header bits can corrupt packet boundaries.

## Test/Build Signals
Signals include RMNet driver builds, packet capture validation of MAP headers, mux ID tests, and checksum offload tests for uplink/downlink paths.
