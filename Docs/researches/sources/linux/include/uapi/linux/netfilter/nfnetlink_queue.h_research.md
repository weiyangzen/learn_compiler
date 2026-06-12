# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_queue.h

## Purpose
`nfnetlink_queue.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFNETLINK_QUEUE_H` protects a header with 130 source lines, 2 direct includes, 12 exported macros, 6 enums, 6 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFQA` (12).

Key structs/unions:
- `nfqnl_msg_packet_hdr`
- `nfqnl_msg_packet_hw`
- `nfqnl_msg_packet_timestamp`
- `nfqnl_msg_verdict_hdr`
- `nfqnl_msg_config_cmd`
- `nfqnl_msg_config_params`

Key enums:
- `nfqnl_msg_types` with 5 entries, including `NFQNL_MSG_PACKET`, `NFQNL_MSG_VERDICT`, `NFQNL_MSG_CONFIG`, `NFQNL_MSG_VERDICT_BATCH`, `NFQNL_MSG_MAX`
- `nfqnl_vlan_attr` with 4 entries, including `NFQA_VLAN_UNSPEC`, `NFQA_VLAN_PROTO`, `NFQA_VLAN_TCI`, `__NFQA_VLAN_MAX`
- `nfqnl_attr_type` with 24 entries, including `NFQA_UNSPEC`, `NFQA_PACKET_HDR`, `NFQA_VERDICT_HDR`, `NFQA_MARK`, `NFQA_TIMESTAMP`, plus 19 more
- `nfqnl_msg_config_cmds` with 5 entries, including `NFQNL_CFG_CMD_NONE`, `NFQNL_CFG_CMD_BIND`, `NFQNL_CFG_CMD_UNBIND`, `NFQNL_CFG_CMD_PF_BIND`, `NFQNL_CFG_CMD_PF_UNBIND`
- `nfqnl_config_mode` with 3 entries, including `NFQNL_COPY_NONE`, `NFQNL_COPY_META`, `NFQNL_COPY_PACKET`
- `nfqnl_attr_config` with 7 entries, including `NFQA_CFG_UNSPEC`, `NFQA_CFG_CMD`, `NFQA_CFG_PARAMS`, `NFQA_CFG_QUEUE_MAXLEN`, `NFQA_CFG_MASK`, plus 2 more

Representative macros and constants:
- `NFQA_VLAN_MAX` = `(__NFQA_VLAN_MAX - 1)`
- `NFQA_MAX` = `(__NFQA_MAX - 1)`
- `NFQA_CFG_MAX` = `(__NFQA_CFG_MAX-1)`
- `NFQA_CFG_F_FAIL_OPEN` = `(1 << 0)`
- `NFQA_CFG_F_CONNTRACK` = `(1 << 1)`
- `NFQA_CFG_F_GSO` = `(1 << 2)`
- `NFQA_CFG_F_UID_GID` = `(1 << 3)`
- `NFQA_CFG_F_SECCTX` = `(1 << 4)`
- Plus 4 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/netfilter/nfnetlink.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_queue.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_queue.h_research.md` and leaves checklist state unchanged.
