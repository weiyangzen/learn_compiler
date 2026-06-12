# Research: sources/linux/include/uapi/linux/wireguard.h

## Purpose
Defines the generic netlink UAPI for configuring and inspecting WireGuard interfaces.

## Important APIs/data structures
Exports generic netlink family name/version, key length, device/peer/allowed-ip flag enums, nested attribute enums for devices, peers, and allowed IPs, and command IDs for get/set device.

## Control flow
User space sends generic netlink `WG_CMD_GET_DEVICE` or `WG_CMD_SET_DEVICE` messages with nested device, peer, and allowed-IP attributes; flags control replace/remove/update behavior.

## Dependencies
The header is self-contained constants/enums and does not include type headers.

## Integration points
Used by `wg`, network managers, kernel WireGuard generic netlink handlers, and configuration orchestration tools.

## Risks
Nested attribute policy must match these enum values. Key fields are fixed 32 bytes, and flag combinations can accidentally replace peers or allowed IPs.

## Test/build signals
Signals include generic netlink family discovery, setting private key/listen port/fwmark, adding/removing peers, replacing allowed IPs, and dumping device state.
