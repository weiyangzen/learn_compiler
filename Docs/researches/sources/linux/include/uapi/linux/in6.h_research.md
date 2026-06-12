# Research: sources/linux/include/uapi/linux/in6.h

## Purpose
Defines core IPv6 socket ABI structures, protocol numbers, flow-label controls, socket options, extension-header constants, and address helper macros.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IN6_H`, 119 object-like macros, 0 function-like macros, 4 named struct/union declarations, 0 enum declarations. Named structures/unions: `in6_addr`, `sockaddr_in6`, `ipv6_mreq`, `in6_flowlabel_req`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `IPV6_PRIORITY` (16), `IPV6_FL` (12), `IPPROTO` (7), `IPV6_TLV` (7), `IPV6_PREFER` (7), `IPV6_PMTUDISC` (6), `IPV6_FLOWINFO` (4), `IPV6_MULTICAST` (4).

Representative constants and aliases:
- `s6_addr` = `in6_u.u6_addr8`
- `s6_addr16` = `in6_u.u6_addr16`
- `s6_addr32` = `in6_u.u6_addr32`
- `ipv6mr_acaddr` = `ipv6mr_multiaddr`
- `IPV6_FL_A_GET` = `0`
- `IPV6_PRIORITY_11` = `0x0b00`
- `IPV6_UNICAST_HOPS` = `16`
- `IPV6_HOPLIMIT` = `52`
- `IPV6_RECVORIGDSTADDR` = `IPV6_ORIGDSTADDR`
- `IPV6_TRANSPARENT` = `75`
- `IPV6_UNICAST_IF` = `76`
- `IPV6_RECVFRAGSIZE` = `77`
- `IPV6_FREEBIND` = `78`
- `IPV6_FL_A_PUT` = `1`

## Control Flow
IPv6 applications use sockaddr_in6/in6_addr with bind/connect/sendmsg and configure behavior through IPV6_* options and flow-label requests.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<linux/libc-compat.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IPv6 socket code, libc wrappers, extension-header parsing, multicast membership, and network tools all rely on these values.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
The header is gated by libc compatibility macros; flow-label, address union, and protocol option layout changes can break portable user space.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IPv6 socket selftests, libc header compatibility builds, multicast/flow-label tests, and cross-endian/cross-arch builds are signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
