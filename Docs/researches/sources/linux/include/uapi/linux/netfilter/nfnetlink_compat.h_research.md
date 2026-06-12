# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_compat.h

## Purpose
`nfnetlink_compat.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFNETLINK_COMPAT_H` protects a header with 64 source lines, 1 direct includes, 21 exported macros, 0 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFA` (12), `NF` (6), `NFM` (2), `NFNL` (1).

Key structs/unions:
- `nfattr`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `NF_NETLINK_CONNTRACK_NEW` = `0x00000001`
- `NF_NETLINK_CONNTRACK_UPDATE` = `0x00000002`
- `NF_NETLINK_CONNTRACK_DESTROY` = `0x00000004`
- `NF_NETLINK_CONNTRACK_EXP_NEW` = `0x00000008`
- `NF_NETLINK_CONNTRACK_EXP_UPDATE` = `0x00000010`
- `NF_NETLINK_CONNTRACK_EXP_DESTROY` = `0x00000020`
- `NFNL_NFA_NEST` = `0x8000`
- `NFA_TYPE(attr)` = `((attr)->nfa_type & 0x7fff)`
- Plus 13 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_compat.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_compat.h_research.md` and leaves checklist state unchanged.
