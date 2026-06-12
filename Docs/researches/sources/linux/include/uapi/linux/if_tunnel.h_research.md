# Research: sources/linux/include/uapi/linux/if_tunnel.h

## Purpose
Exports legacy tunnel ioctls, GRE flag helpers, IP tunnel parameter structures, 6rd/PRL structures, and netlink attributes for tunnel, GRE, ERSPAN, VTI, and FOU/GUE encapsulation.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_IF_TUNNEL_H_`, 51 object-like macros, 7 function-like macros, 3 named struct/union declarations, 5 enum declarations. Named structures/unions: `ip_tunnel_parm`, `ip_tunnel_prl`, `ip_tunnel_6rd`. Enum namespaces: `<anonymous>`, `tunnel_encap_types`, `<anonymous>`, `<anonymous>`, `<anonymous>`. Function-like helper macros: `GRE_IS_CSUM(f)`, `GRE_IS_ROUTING(f)`, `GRE_IS_KEY(f)`, `GRE_IS_SEQ(f)`, `GRE_IS_STRICT(f)`, `GRE_IS_REC(f)`, `GRE_IS_ACK(f)`. Dominant constant families: `TUNNEL` (20), `GRE` (13), `SIOCGETTUNNEL` (1), `SIOCADDTUNNEL` (1), `SIOCDELTUNNEL` (1), `SIOCCHGTUNNEL` (1), `SIOCGETPRL` (1), `SIOCADDPRL` (1).

Representative constants and aliases:
- `SIOCGETTUNNEL` = `(SIOCDEVPRIVATE + 0)`
- `SIOCADDTUNNEL` = `(SIOCDEVPRIVATE + 1)`
- `SIOCDELTUNNEL` = `(SIOCDEVPRIVATE + 2)`
- `SIOCCHGTUNNEL` = `(SIOCDEVPRIVATE + 3)`
- `SIOCGETPRL` = `(SIOCDEVPRIVATE + 4)`
- `GRE_CSUM` = `__cpu_to_be16(0x8000)`
- `IFLA_IPTUN_MAX` = `(__IFLA_IPTUN_MAX - 1)`
- `TUNNEL_STRICT` = `__cpu_to_be16(0x10)`
- `TUNNEL_VXLAN_OPT` = `__cpu_to_be16(0x1000)`
- `TUNNEL_NOCACHE` = `__cpu_to_be16(0x2000)`
- `TUNNEL_ERSPAN_OPT` = `__cpu_to_be16(0x4000)`
- `TUNNEL_GTP_OPT` = `__cpu_to_be16(0x8000)`
- `TUNNEL_OPTIONS_PRESENT` = `\`
- `SIOCADDPRL` = `(SIOCDEVPRIVATE + 5)`

## Control Flow
User space either uses SIOC* tunnel ioctls with ip_tunnel_parm-style structures or rtnetlink IFLA_* tunnel attributes to create and modify tunnel devices.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<linux/if.h>`, `<linux/ip.h>`, `<linux/in6.h>`, `<asm/byteorder.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
ip tunnel tooling, GRE/SIT/IPIP/VTI/ERSPAN drivers, rtnetlink link creation, and encapsulation offload code consume these definitions.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
GRE flag bit layout, byte order, legacy ioctl structures, and netlink attribute namespaces coexist; mixing the APIs can lose fields.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
iproute2 tunnel commands, GRE/SIT/VTI selftests, endian builds, and rtnetlink policy coverage are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
