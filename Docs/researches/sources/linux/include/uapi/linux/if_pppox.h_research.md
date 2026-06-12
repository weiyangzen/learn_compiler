# Research: sources/linux/include/uapi/linux/if_pppox.h

## Purpose
Defines the PPPoX socket ABI for PPPoE, PPPoL2TP, and PPTP address families, plus PPPoE discovery/session packet constants.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI__LINUX_IF_PPPOX_H`, 22 object-like macros, 0 function-like macros, 9 named struct/union declarations, 0 enum declarations. Named structures/unions: `pppoe_addr`, `pptp_addr`, `sockaddr_pppox`, `sockaddr_pppol2tp`, `sockaddr_pppol2tpin6`, `sockaddr_pppol2tpv3`, `sockaddr_pppol2tpv3in6`, `pppoe_tag`, `pppoe_hdr`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `PTT` (10), `PX` (4), `AF` (1), `PF` (1), `PADI` (1), `PADO` (1), `PADR` (1), `PADS` (1).

Representative constants and aliases:
- `AF_PPPOX` = `24`
- `PF_PPPOX` = `AF_PPPOX`
- `PX_PROTO_OE` = `0`
- `PX_PROTO_OL2TP` = `1`
- `PX_PROTO_PPTP` = `2`
- `PX_MAX_PROTO` = `3`
- `PTT_EOL` = `__cpu_to_be16(0x0000)`
- `PTT_VENDOR` = `__cpu_to_be16(0x0105)`
- `PTT_RELAY_SID` = `__cpu_to_be16(0x0110)`
- `PTT_SRV_ERR` = `__cpu_to_be16(0x0201)`
- `PTT_SYS_ERR` = `__cpu_to_be16(0x0202)`
- `PTT_GEN_ERR` = `__cpu_to_be16(0x0203)`
- `PPPOE_SES_HLEN` = `8`
- `PADI_CODE` = `0x09`

## Control Flow
User space fills sockaddr_pppox with a protocol selector and protocol-specific address union, then uses socket bind/connect/send paths; PPPoE tags and headers describe discovery frames.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<asm/byteorder.h>`, `<linux/socket.h>`, `<linux/if.h>`, `<linux/if_ether.h>`, `<linux/if_pppol2tp.h>`, `<linux/in.h>`, `<linux/in6.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
PPPoE clients, PPP daemons, L2TP wrappers, socket family registration, Ethernet protocol code, and byte-order helpers use this header.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
The union layout depends on the px_proto discriminator, and PPPoE header bitfields vary with byte order; tag length handling needs strict bounds.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
PPPoE discovery/session tests, PPP daemon builds, and big-endian/little-endian compile coverage are strong signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
