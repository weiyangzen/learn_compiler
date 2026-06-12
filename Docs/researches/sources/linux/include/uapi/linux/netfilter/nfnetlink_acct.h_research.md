# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_acct.h

## Purpose
`nfnetlink_acct.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_NFNL_ACCT_H_` protects a header with 46 source lines, 0 direct includes, 3 exported macros, 4 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFACCT` (3).

Key structs/unions:
- None declared in this header.

Key enums:
- `nfnl_acct_msg_types` with 6 entries, including `NFNL_MSG_ACCT_NEW`, `NFNL_MSG_ACCT_GET`, `NFNL_MSG_ACCT_GET_CTRZERO`, `NFNL_MSG_ACCT_DEL`, `NFNL_MSG_ACCT_OVERQUOTA`, plus 1 more
- `nfnl_acct_flags` with 3 entries, including `NFACCT_F_QUOTA_PKTS`, `NFACCT_F_QUOTA_BYTES`, `NFACCT_F_OVERQUOTA`
- `nfnl_acct_type` with 10 entries, including `NFACCT_UNSPEC`, `NFACCT_NAME`, `NFACCT_PKTS`, `NFACCT_BYTES`, `NFACCT_USE`, plus 5 more
- `nfnl_attr_filter_type` with 4 entries, including `NFACCT_FILTER_UNSPEC`, `NFACCT_FILTER_MASK`, `NFACCT_FILTER_VALUE`, `__NFACCT_FILTER_MAX`

Representative macros and constants:
- `NFACCT_NAME_MAX` = `32`
- `NFACCT_MAX` = `(__NFACCT_MAX - 1)`
- `NFACCT_FILTER_MAX` = `(__NFACCT_FILTER_MAX - 1)`

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_acct.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_acct.h_research.md` and leaves checklist state unchanged.
