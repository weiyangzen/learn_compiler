# Research: sources/linux/include/uapi/linux/hdlc.h

## Purpose
This small header defines generic HDLC MTU/MRU limits for Linux UAPI consumers. It gives serial WAN and frame-relay code common maximum receive/transmit sizing constants.

## Important APIs and Data Structures
`HDLC_MAX_MTU` defines a 1500-byte Ethernet-like maximum transmit unit. `HDLC_MAX_MRU` is defined according to whether frame-relay Ethernet/VLAN overhead is considered, with a fallback value of 1600 for frame relay requirements.

## Control Flow
The file has no executable flow. Drivers and tools use the constants while validating or sizing HDLC-related interfaces and buffers.

## Dependencies
The header is self-contained.

## Integration Points
It is used alongside `linux/hdlc/ioctl.h` and network interface settings for synchronous serial, raw HDLC, PPP, Cisco HDLC, and frame relay modes.

## Risks
The conditional definition of `HDLC_MAX_MRU` reflects compatibility history. Code must not assume these constants describe every hardware maximum; drivers may still impose narrower limits.

## Test and Build Signals
Build signals are include compatibility in HDLC tools and drivers. Runtime signals include interface MTU/MRU validation and successful packet transfer at supported boundary sizes.
