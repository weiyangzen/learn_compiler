# Research: sources/linux/include/uapi/linux/ip.h

## Purpose
`ip.h` defines UAPI constants and wire-format structures for IPv4 headers, IPv4 options, IPsec-related IPv4 extension headers, IPTFS headers, and IPv4 per-device configuration indices.

## Important APIs/Data Structures
Important structures are `struct iphdr`, `ip_auth_hdr`, `ip_esp_hdr`, `ip_comp_hdr`, `ip_beet_phdr`, `ip_iptfs_hdr`, and `ip_iptfs_cc_hdr`. The `iphdr` bitfields depend on byte order and group source/destination addresses with `__struct_group`. Macros define TOS/precedence masks, option classes, common option numbers, default TTL values, maximum option length, and timestamp option modes. The `IPV4_DEVCONF_*` enum indexes IPv4 device configuration entries.

## Control Flow
Networking code and user-space packet tools interpret packet bytes by casting or serializing these structures in network byte order. TOS and option macros are used to extract or construct header fields before packets enter socket, raw packet, or tunnel/IPsec paths. Device configuration indices are used by sysctl/netlink-facing code to address specific IPv4 interface settings.

## Dependencies
The header includes `<linux/types.h>`, `<linux/stddef.h>`, and `<asm/byteorder.h>`. It depends on endian macros for the `version` and `ihl` bitfield layout and on UAPI big-endian scalar typedefs.

## Integration Points
This file integrates with raw sockets, packet capture/injection tools, IPv4 routing and sysctl configuration, IPsec AH/ESP/IPComp handling, BEET mode, and IPTFS packet formatting.

## Risks
The `iphdr` layout is endian-sensitive and must not be copied into packed on-disk assumptions without considering compiler bitfield behavior. Variable-length arrays represent packet tails, so callers must validate lengths before access. Option parsing is historically complex; malformed option lengths and alignment around AH/ESP data are common bug sources.

## Test/Build Signals
Build checks should compile consumers on both endian configurations where possible. Runtime signals include correct decoding of IPv4 version/IHL, TOS/precedence masks, option offsets, AH/ESP sequence fields, and stable `IPV4_DEVCONF_MAX` indexing for configuration tables.
