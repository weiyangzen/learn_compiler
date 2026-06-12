# Research: sources/linux/include/uapi/linux/hdlc/ioctl.h

## Purpose
This header defines legacy generic HDLC ioctl payloads and constants for configuring synchronous serial WAN interfaces. It covers clocking, line encoding, parity, LMI, raw HDLC, Cisco HDLC, Frame Relay, PPP, X.25, and Ethernet-over-HDLC/FR PVC settings.

## Important APIs and Data Structures
Constants such as `CLOCK_*`, `ENCODING_*`, `PARITY_*`, and `LMI_*` define physical and protocol settings. Typedef structs include clock, encoding, parity, raw HDLC, Cisco, Frame Relay, PPP, X.25, and Frame Relay PVC configuration payloads.

## Control Flow
User space fills an `ifreq`/`if_settings` path with one of these protocol-specific payloads and submits network-device ioctls to query or set interface/protocol state. The selected protocol determines which struct layout is valid.

## Dependencies
The header is self-contained but is normally included through `linux/if.h`, where `if_settings` references these protocol structs.

## Integration Points
It integrates with generic HDLC network drivers and utilities such as sethdlc-style configuration tools. `GENERIC_HDLC_VERSION` synchronizes utility expectations with the kernel ABI.

## Risks
The ABI uses legacy typedef structs with protocol-dependent interpretation. Supplying the wrong payload for an `IF_PROTO_*` value can misconfigure a line. Clock/encoding/parity constants must match hardware capabilities.

## Test and Build Signals
Build signals include compilation of HDLC configuration tools. Runtime signals include successful query/set operations, protocol changes reflected in interface state, and data-plane traffic for raw HDLC, PPP, Cisco, or Frame Relay modes.
