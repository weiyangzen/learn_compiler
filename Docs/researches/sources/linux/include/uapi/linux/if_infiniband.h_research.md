# Research: sources/linux/include/uapi/linux/if_infiniband.h

## Purpose
This header defines the link-layer address length for IP over InfiniBand interfaces. It gives UAPI consumers the hardware-address size used by IPoIB.

## Important APIs and Data Structures
`INFINIBAND_ALEN` is the sole exported constant and defines a 20-octet IPoIB hardware address.

## Control Flow
There is no executable code. Network tools and packet consumers use the constant when sizing or interpreting InfiniBand hardware addresses.

## Dependencies
The header is self-contained.

## Integration Points
It integrates with IPoIB network-device reporting, address display tools, neighbor handling, and packet decoders that need the correct address length.

## Risks
InfiniBand link-layer addresses are not Ethernet MAC addresses. Consumers that hard-code six-byte addresses will truncate or misinterpret IPoIB addresses.

## Test and Build Signals
Build signals include IPoIB-aware tooling compiling. Runtime signals include correct hardware-address display, neighbor entries with 20-byte addresses, and no truncation in interface queries.
