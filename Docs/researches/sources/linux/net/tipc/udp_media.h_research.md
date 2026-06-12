# Research: sources/linux/net/tipc/udp_media.h

## Purpose

`udp_media.h` declares the UDP bearer netlink helpers and provides a small MTU validation helper for TIPC over UDP.

## Important APIs/Data Structures

- The header is compiled only when `CONFIG_TIPC_MEDIA_UDP` is enabled.
- `tipc_udp_nl_bearer_add()` adds a remote UDP peer to an existing bearer from netlink attributes.
- `tipc_udp_nl_add_bearer_data()` serializes UDP bearer local/remote data into a netlink message.
- `tipc_udp_nl_dump_remoteip()` dumps configured remote replicast peers.
- `tipc_udp_mtu_bad()` checks whether a configured MTU is large enough for TIPC minimum bearer MTU plus IPv4 and UDP headers.

## Control Flow

Bearer netlink code calls the declared helper functions when managing a UDP media bearer. MTU validation can be used before applying bearer settings; it warns and returns true when the MTU is too small, otherwise returns false.

## Dependencies

The header includes `<linux/ip.h>` and `<linux/udp.h>` for `struct iphdr` and `struct udphdr`. It depends on TIPC bearer/netlink types and `TIPC_MIN_BEARER_MTU` being visible to callers.

## Integration Points

- `udp_media.c` implements the declared netlink helpers.
- TIPC bearer configuration code uses these helpers to handle UDP-specific netlink attributes.
- MTU validation protects the UDP media implementation from configurations that cannot carry minimum TIPC packets.

## Risks

- The inline MTU check uses IPv4 header size; IPv6 paths have different overhead and are handled elsewhere in UDP media setup.
- The declarations are hidden behind `CONFIG_TIPC_MEDIA_UDP`, so callers must also be conditionally compiled.
- Warning behavior in `tipc_udp_mtu_bad()` can be noisy if called repeatedly on invalid input.

## Test/Build Signals

- Builds with `CONFIG_TIPC_MEDIA_UDP=y/m` should compile the declarations against `udp_media.c`.
- Invalid MTU configuration should trigger the warning and be rejected by caller policy.
- Netlink add/dump operations validate the function signatures and UDP bearer integration.
