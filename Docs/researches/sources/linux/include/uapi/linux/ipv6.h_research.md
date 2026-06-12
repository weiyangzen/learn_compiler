# Research: sources/linux/include/uapi/linux/ipv6.h

## Purpose
`ipv6.h` defines IPv6 UAPI wire structures, ancillary data structures, routing/option header layouts, the fixed IPv6 header, and per-interface IPv6 device configuration indices.

## Important APIs/Data Structures
Key structures include `in6_pktinfo`, `ip6_mtuinfo`, `in6_ifreq`, `ipv6_rt_hdr`, `ipv6_opt_hdr`, `rt0_hdr`, `rt2_hdr`, `ipv6_destopt_hao`, and `ipv6hdr`. Constants define `IPV6_MIN_MTU`, routing header types, strict source-route flags, router alert values, and aliases for destination and hop-by-hop option headers. The `DEVCONF_*` enum indexes IPv6 interface configuration.

## Control Flow
Socket ancillary-data paths use `in6_pktinfo` and `ip6_mtuinfo` to pass packet/interface and path MTU data. Packet parsing uses routing and option header structures to step through extension headers. Interface configuration code uses `in6_ifreq` and `DEVCONF_*` indices to manage address and IPv6 behavior.

## Dependencies
The header includes `<linux/libc-compat.h>`, `<linux/types.h>`, `<linux/stddef.h>`, `<linux/in6.h>`, and `<asm/byteorder.h>`. Some structures are conditionally defined based on libc compatibility macros.

## Integration Points
It integrates with IPv6 sockets, raw packet tools, neighbor discovery, router advertisements, segment routing, RPL, IOAM6 configuration, and sysctl/netlink device configuration paths.

## Risks
The fixed header uses endian-dependent bitfields for version and priority. Routing header type 0 and strict source route constants are deprecated but still present for ABI compatibility. Packed option structures and flexible address arrays require careful bounds checks when parsing packet data.

## Test/Build Signals
Build tests should cover libc compatibility configurations and endian variants. Runtime signals include correct ancillary data round trips, IPv6 minimum MTU behavior, extension header parsing, and stable mapping between `DEVCONF_*` indices and interface settings.
