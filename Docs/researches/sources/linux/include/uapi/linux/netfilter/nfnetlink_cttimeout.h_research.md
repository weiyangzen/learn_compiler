# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_cttimeout.h

## Purpose
`nfnetlink_cttimeout.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_CTTIMEOUT_NETLINK_H` protects a header with 119 source lines, 1 direct includes, 11 exported macros, 11 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `CTA` (10), `CTNL` (1).

Key structs/unions:
- None declared in this header.

Key enums:
- `ctnl_timeout_msg_types` with 6 entries, including `IPCTNL_MSG_TIMEOUT_NEW`, `IPCTNL_MSG_TIMEOUT_GET`, `IPCTNL_MSG_TIMEOUT_DELETE`, `IPCTNL_MSG_TIMEOUT_DEFAULT_SET`, `IPCTNL_MSG_TIMEOUT_DEFAULT_GET`, plus 1 more
- `ctattr_timeout` with 7 entries, including `CTA_TIMEOUT_UNSPEC`, `CTA_TIMEOUT_NAME`, `CTA_TIMEOUT_L3PROTO`, `CTA_TIMEOUT_L4PROTO`, `CTA_TIMEOUT_DATA`, plus 2 more
- `ctattr_timeout_generic` with 3 entries, including `CTA_TIMEOUT_GENERIC_UNSPEC`, `CTA_TIMEOUT_GENERIC_TIMEOUT`, `__CTA_TIMEOUT_GENERIC_MAX`
- `ctattr_timeout_tcp` with 13 entries, including `CTA_TIMEOUT_TCP_UNSPEC`, `CTA_TIMEOUT_TCP_SYN_SENT`, `CTA_TIMEOUT_TCP_SYN_RECV`, `CTA_TIMEOUT_TCP_ESTABLISHED`, `CTA_TIMEOUT_TCP_FIN_WAIT`, plus 8 more
- `ctattr_timeout_udp` with 4 entries, including `CTA_TIMEOUT_UDP_UNSPEC`, `CTA_TIMEOUT_UDP_UNREPLIED`, `CTA_TIMEOUT_UDP_REPLIED`, `__CTA_TIMEOUT_UDP_MAX`
- `ctattr_timeout_udplite` with 4 entries, including `CTA_TIMEOUT_UDPLITE_UNSPEC`, `CTA_TIMEOUT_UDPLITE_UNREPLIED`, `CTA_TIMEOUT_UDPLITE_REPLIED`, `__CTA_TIMEOUT_UDPLITE_MAX`

Representative macros and constants:
- `CTA_TIMEOUT_MAX` = `(__CTA_TIMEOUT_MAX - 1)`
- `CTA_TIMEOUT_GENERIC_MAX` = `(__CTA_TIMEOUT_GENERIC_MAX - 1)`
- `CTA_TIMEOUT_TCP_MAX` = `(__CTA_TIMEOUT_TCP_MAX - 1)`
- `CTA_TIMEOUT_UDP_MAX` = `(__CTA_TIMEOUT_UDP_MAX - 1)`
- `CTA_TIMEOUT_UDPLITE_MAX` = `(__CTA_TIMEOUT_UDPLITE_MAX - 1)`
- `CTA_TIMEOUT_ICMP_MAX` = `(__CTA_TIMEOUT_ICMP_MAX - 1)`
- `CTA_TIMEOUT_DCCP_MAX` = `(__CTA_TIMEOUT_DCCP_MAX - 1)`
- `CTA_TIMEOUT_SCTP_MAX` = `(__CTA_TIMEOUT_SCTP_MAX - 1)`
- Plus 3 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/netfilter/nfnetlink.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_cttimeout.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_cttimeout.h_research.md` and leaves checklist state unchanged.
