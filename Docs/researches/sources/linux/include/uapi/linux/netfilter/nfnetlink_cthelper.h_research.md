# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_cthelper.h

## Purpose
`nfnetlink_cthelper.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFNL_CTHELPER_H_` protects a header with 56 source lines, 0 direct includes, 6 exported macros, 5 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFCTH` (4), `NFCT` (2).

Key structs/unions:
- None declared in this header.

Key enums:
- `nfnl_cthelper_msg_types` with 4 entries, including `NFNL_MSG_CTHELPER_NEW`, `NFNL_MSG_CTHELPER_GET`, `NFNL_MSG_CTHELPER_DEL`, `NFNL_MSG_CTHELPER_MAX`
- `nfnl_cthelper_type` with 8 entries, including `NFCTH_UNSPEC`, `NFCTH_NAME`, `NFCTH_TUPLE`, `NFCTH_QUEUE_NUM`, `NFCTH_POLICY`, plus 3 more
- `nfnl_cthelper_policy_type` with 8 entries, including `NFCTH_POLICY_SET_UNSPEC`, `NFCTH_POLICY_SET_NUM`, `NFCTH_POLICY_SET`, `NFCTH_POLICY_SET1`, `NFCTH_POLICY_SET2`, plus 3 more
- `nfnl_cthelper_pol_type` with 5 entries, including `NFCTH_POLICY_UNSPEC`, `NFCTH_POLICY_NAME`, `NFCTH_POLICY_EXPECT_MAX`, `NFCTH_POLICY_EXPECT_TIMEOUT`, `__NFCTH_POLICY_MAX`
- `nfnl_cthelper_tuple_type` with 4 entries, including `NFCTH_TUPLE_UNSPEC`, `NFCTH_TUPLE_L3PROTONUM`, `NFCTH_TUPLE_L4PROTONUM`, `__NFCTH_TUPLE_MAX`

Representative macros and constants:
- `NFCT_HELPER_STATUS_DISABLED` = `0`
- `NFCT_HELPER_STATUS_ENABLED` = `1`
- `NFCTH_MAX` = `(__NFCTH_MAX - 1)`
- `NFCTH_POLICY_SET_MAX` = `(__NFCTH_POLICY_SET_MAX - 1)`
- `NFCTH_POLICY_MAX` = `(__NFCTH_POLICY_MAX - 1)`
- `NFCTH_TUPLE_MAX` = `(__NFCTH_TUPLE_MAX - 1)`

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_cthelper.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_cthelper.h_research.md` and leaves checklist state unchanged.
