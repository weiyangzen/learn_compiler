# Research: sources/linux/include/uapi/linux/nexthop.h

## Purpose
`nexthop.h` defines a userspace ABI for netlink-oriented kernel communication in this subsystem. It belongs to the routing nexthop netlink ABI and is consumed by iproute2 nexthop commands, rtnetlink route objects, and kernel nexthop management. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_LINUX_NEXTHOP_H` protects a header with 157 source lines, 1 direct includes, 9 exported macros, 6 enums, 2 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NHA` (8), `NEXTHOP` (1).

Key structs/unions:
- `nhmsg`
- `nexthop_grp`

Key enums:
- `(anonymous enum)` with 3 entries, including `NEXTHOP_GRP_TYPE_MPATH`, `NEXTHOP_GRP_TYPE_RES`, `__NEXTHOP_GRP_TYPE_MAX`
- `(anonymous enum)` with 19 entries, including `NHA_UNSPEC`, `NHA_ID`, `NHA_GROUP`, `NHA_GROUP_TYPE`, `NHA_BLACKHOLE`, plus 14 more
- `(anonymous enum)` with 7 entries, including `NHA_RES_GROUP_UNSPEC`, `NHA_RES_GROUP_PAD`, `NHA_RES_GROUP_BUCKETS`, `NHA_RES_GROUP_IDLE_TIMER`, `NHA_RES_GROUP_UNBALANCED_TIMER`, plus 2 more
- `(anonymous enum)` with 6 entries, including `NHA_RES_BUCKET_UNSPEC`, `NHA_RES_BUCKET_PAD`, `NHA_RES_BUCKET_INDEX`, `NHA_RES_BUCKET_IDLE_TIME`, `NHA_RES_BUCKET_NH_ID`, plus 1 more
- `(anonymous enum)` with 3 entries, including `NHA_GROUP_STATS_UNSPEC`, `NHA_GROUP_STATS_ENTRY`, `__NHA_GROUP_STATS_MAX`
- `(anonymous enum)` with 5 entries, including `NHA_GROUP_STATS_ENTRY_UNSPEC`, `NHA_GROUP_STATS_ENTRY_ID`, `NHA_GROUP_STATS_ENTRY_PACKETS`, `NHA_GROUP_STATS_ENTRY_PACKETS_HW`, `__NHA_GROUP_STATS_ENTRY_MAX`

Representative macros and constants:
- `NEXTHOP_GRP_TYPE_MAX` = `(__NEXTHOP_GRP_TYPE_MAX - 1)`
- `NHA_OP_FLAG_DUMP_STATS` = `BIT(0)`
- `NHA_OP_FLAG_DUMP_HW_STATS` = `BIT(1)`
- `NHA_OP_FLAG_RESP_GRP_RESVD_0` = `BIT(31)`
- `NHA_MAX` = `(__NHA_MAX - 1)`
- `NHA_RES_GROUP_MAX` = `(__NHA_RES_GROUP_MAX - 1)`
- `NHA_RES_BUCKET_MAX` = `(__NHA_RES_BUCKET_MAX - 1)`
- `NHA_GROUP_STATS_MAX` = `(__NHA_GROUP_STATS_MAX - 1)`
- Plus 1 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are netlink message framing, generic/routing netlink policy code, and userspace tools that map these numeric attributes to commands.

## Integration Points
Integrated through rtnetlink nexthop commands: iproute2 and similar tools encode objects using these enums and attributes, and the kernel validates the nested attributes before updating route nexthop state.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iproute2 or subsystem tool builds that consume the header; netlink policy/selftest coverage for command and attribute parsing. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nexthop.h_research.md` and leaves checklist state unchanged.
