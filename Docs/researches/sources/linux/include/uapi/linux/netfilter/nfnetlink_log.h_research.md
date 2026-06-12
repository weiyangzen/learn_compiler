# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_log.h

## Purpose
`nfnetlink_log.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFNETLINK_LOG_H` protects a header with 112 source lines, 2 direct includes, 9 exported macros, 5 enums, 5 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFULNL` (6), `NFULA` (3).

Key structs/unions:
- `nfulnl_msg_packet_hdr`
- `nfulnl_msg_packet_hw`
- `nfulnl_msg_packet_timestamp`
- `nfulnl_msg_config_cmd`
- `nfulnl_msg_config_mode`

Key enums:
- `nfulnl_msg_types` with 3 entries, including `NFULNL_MSG_PACKET`, `NFULNL_MSG_CONFIG`, `NFULNL_MSG_MAX`
- `nfulnl_vlan_attr` with 4 entries, including `NFULA_VLAN_UNSPEC`, `NFULA_VLAN_PROTO`, `NFULA_VLAN_TCI`, `__NFULA_VLAN_MAX`
- `nfulnl_attr_type` with 23 entries, including `NFULA_UNSPEC`, `NFULA_PACKET_HDR`, `NFULA_MARK`, `NFULA_TIMESTAMP`, `NFULA_IFINDEX_INDEV`, plus 18 more
- `nfulnl_msg_config_cmds` with 5 entries, including `NFULNL_CFG_CMD_NONE`, `NFULNL_CFG_CMD_BIND`, `NFULNL_CFG_CMD_UNBIND`, `NFULNL_CFG_CMD_PF_BIND`, `NFULNL_CFG_CMD_PF_UNBIND`
- `nfulnl_attr_config` with 8 entries, including `NFULA_CFG_UNSPEC`, `NFULA_CFG_CMD`, `NFULA_CFG_MODE`, `NFULA_CFG_NLBUFSIZ`, `NFULA_CFG_TIMEOUT`, plus 3 more

Representative macros and constants:
- `NFULA_VLAN_MAX` = `(__NFULA_VLAN_MAX + 1)`
- `NFULA_MAX` = `(__NFULA_MAX - 1)`
- `NFULA_CFG_MAX` = `(__NFULA_CFG_MAX -1)`
- `NFULNL_COPY_NONE` = `0x00`
- `NFULNL_COPY_META` = `0x01`
- `NFULNL_COPY_PACKET` = `0x02`
- `NFULNL_CFG_F_SEQ` = `0x0001`
- `NFULNL_CFG_F_SEQ_GLOBAL` = `0x0002`
- Plus 1 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/netfilter/nfnetlink.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_log.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_log.h_research.md` and leaves checklist state unchanged.
