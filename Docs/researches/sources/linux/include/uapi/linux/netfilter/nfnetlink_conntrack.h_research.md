# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_conntrack.h

## Purpose
`nfnetlink_conntrack.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_IPCONNTRACK_NETLINK_H` protects a header with 292 source lines, 1 direct includes, 26 exported macros, 25 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `CTA` (26).

Key structs/unions:
- None declared in this header.

Key enums:
- `cntl_msg_types` with 9 entries, including `IPCTNL_MSG_CT_NEW`, `IPCTNL_MSG_CT_GET`, `IPCTNL_MSG_CT_DELETE`, `IPCTNL_MSG_CT_GET_CTRZERO`, `IPCTNL_MSG_CT_GET_STATS_CPU`, plus 4 more
- `ctnl_exp_msg_types` with 5 entries, including `IPCTNL_MSG_EXP_NEW`, `IPCTNL_MSG_EXP_GET`, `IPCTNL_MSG_EXP_DELETE`, `IPCTNL_MSG_EXP_GET_STATS_CPU`, `IPCTNL_MSG_EXP_MAX`
- `ctattr_type` with 31 entries, including `CTA_UNSPEC`, `CTA_TUPLE_ORIG`, `CTA_TUPLE_REPLY`, `CTA_STATUS`, `CTA_PROTOINFO`, plus 26 more
- `ctattr_tuple` with 5 entries, including `CTA_TUPLE_UNSPEC`, `CTA_TUPLE_IP`, `CTA_TUPLE_PROTO`, `CTA_TUPLE_ZONE`, `__CTA_TUPLE_MAX`
- `ctattr_ip` with 6 entries, including `CTA_IP_UNSPEC`, `CTA_IP_V4_SRC`, `CTA_IP_V4_DST`, `CTA_IP_V6_SRC`, `CTA_IP_V6_DST`, plus 1 more
- `ctattr_l4proto` with 11 entries, including `CTA_PROTO_UNSPEC`, `CTA_PROTO_NUM`, `CTA_PROTO_SRC_PORT`, `CTA_PROTO_DST_PORT`, `CTA_PROTO_ICMP_ID`, plus 6 more

Representative macros and constants:
- `CTA_NAT` = `CTA_NAT_SRC`
- `CTA_MAX` = `(__CTA_MAX - 1)`
- `CTA_TUPLE_MAX` = `(__CTA_TUPLE_MAX - 1)`
- `CTA_IP_MAX` = `(__CTA_IP_MAX - 1)`
- `CTA_PROTO_MAX` = `(__CTA_PROTO_MAX - 1)`
- `CTA_PROTOINFO_MAX` = `(__CTA_PROTOINFO_MAX - 1)`
- `CTA_PROTOINFO_TCP_MAX` = `(__CTA_PROTOINFO_TCP_MAX - 1)`
- `CTA_PROTOINFO_DCCP_MAX` = `(__CTA_PROTOINFO_DCCP_MAX - 1)`
- Plus 18 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/netfilter/nfnetlink.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_conntrack.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_conntrack.h_research.md` and leaves checklist state unchanged.
