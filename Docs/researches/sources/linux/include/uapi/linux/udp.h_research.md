# Research: sources/linux/include/uapi/linux/udp.h

## Purpose
This header exports the UDP packet header layout, socket option IDs, and encapsulation type constants.

## Important APIs/Data Structures
`struct udphdr` contains big-endian source port, destination port, length, and checksum fields. Socket options include `UDP_CORK`, `UDP_ENCAP`, checksum controls for IPv6, `UDP_SEGMENT`, and `UDP_GRO`. Encapsulation constants cover ESP-in-UDP, L2TP, GTP, RxRPC, ESP-in-TCP, and OpenVPN-in-UDP.

## Control Flow
Packet parsing reads `struct udphdr` from wire-format data. Socket configuration uses the option constants with setsockopt/getsockopt to control segmentation, GRO, checksums, corking, or encapsulation behavior.

## Dependencies
It includes `linux/types.h` for endian and checksum types.

## Integration Points
It integrates userspace networking programs, packet parsers, tunnel implementations, and kernel UDP socket code.

## Risks
Fields are wire endian, so host-endian interpretation is a common source of bugs. Encapsulation constants overlap with xfrm and tunnel expectations and must remain stable.

## Test/Build Signals
Build signals include userspace packet tools compiling against the header. Runtime signals include correct packet decoding, accepted UDP socket options, and expected tunnel encapsulation behavior.
