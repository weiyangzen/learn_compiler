# Research: sources/linux/include/uapi/linux/if_pppol2tp.h

## Purpose
Defines sockaddr payloads and tunnel/session address structures for PPP over L2TP over IPv4, IPv6, and L2TPv3.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI__LINUX_IF_PPPOL2TP_H`, 0 object-like macros, 0 function-like macros, 4 named struct/union declarations, 2 enum declarations. Named structures/unions: `pppol2tp_addr`, `pppol2tpin6_addr`, `pppol2tpv3_addr`, `pppol2tpv3in6_addr`. Enum namespaces: `<anonymous>`, `<anonymous>`. Function-like helper macros: none. Dominant constant families: none.

Representative constants and aliases:
- No object-like constants are defined locally.

## Control Flow
Applications bind/connect PPPoL2TP sockets using the proper sockaddr form; fields identify process fd, tunnel/session IDs, peer tunnel/session IDs, and local/remote IP addresses.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<linux/l2tp.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
PPPoX sockets, L2TP kernel code, PPP daemons, and VPN setup utilities share these layouts.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
IPv4, IPv6, v2, and v3 structures are similar but not interchangeable; session and tunnel ID width/order must match the selected protocol variant.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
PPPoL2TP socket setup tests, VPN interoperability, and cross-architecture structure-size checks are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
