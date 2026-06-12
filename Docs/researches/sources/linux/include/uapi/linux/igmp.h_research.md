# Research: sources/linux/include/uapi/linux/igmp.h

## Purpose
Defines IGMP packet layouts, message types, group record modes, host state constants, timer scaling, and well-known multicast addresses.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IGMP_H`, 31 object-like macros, 0 function-like macros, 4 named struct/union declarations, 0 enum declarations. Named structures/unions: `igmphdr`, `igmpv3_grec`, `igmpv3_report`, `igmpv3_query`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `IGMP` (22), `IGMPV3` (8), `IGMPV2` (1).

Representative constants and aliases:
- `IGMPV3_MODE_IS_INCLUDE` = `1`
- `IGMPV3_MODE_IS_EXCLUDE` = `2`
- `IGMPV3_CHANGE_TO_INCLUDE` = `3`
- `IGMPV3_CHANGE_TO_EXCLUDE` = `4`
- `IGMPV3_ALLOW_NEW_SOURCES` = `5`
- `IGMP_HOST_MEMBERSHIP_REPORT` = `0x12`
- `IGMP_MTRACE` = `0x1f`
- `IGMP_MAX_HOST_REPORT_DELAY` = `10`
- `IGMP_ALL_HOSTS` = `htonl(0xE0000001L)`
- `IGMP_ALL_ROUTER` = `htonl(0xE0000002L)`
- `IGMPV3_ALL_MCR` = `htonl(0xE0000016L)`
- `IGMP_LOCAL_GROUP` = `htonl(0xE0000000L)`
- `IGMP_LOCAL_GROUP_MASK` = `htonl(0xFFFFFF00L)`
- `IGMPV3_BLOCK_OLD_SOURCES` = `6`

## Control Flow
IPv4 multicast code parses igmphdr or IGMPv3 query/report records, interprets type/mode constants, and updates group membership state outside this header.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<asm/byteorder.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IPv4 multicast sockets, router protocols, packet analyzers, and kernel IGMP implementation use these structures.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Variable-length IGMPv3 records require careful bounds checks; byte order and packed protocol structure assumptions matter.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Multicast selftests, packet parser tests, and compile checks against linux/types.h/byteorder are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
