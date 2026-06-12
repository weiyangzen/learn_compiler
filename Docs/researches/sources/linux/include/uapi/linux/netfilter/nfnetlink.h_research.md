# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink.h

## Purpose
`nfnetlink.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_NFNETLINK_H` protects a header with 82 source lines, 2 direct includes, 31 exported macros, 2 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFNL` (19), `NFNLGRP` (11), `NFNETLINK` (1).

Key structs/unions:
- `nfgenmsg`

Key enums:
- `nfnetlink_groups` with 11 entries, including `NFNLGRP_NONE`, `NFNLGRP_CONNTRACK_NEW`, `NFNLGRP_CONNTRACK_UPDATE`, `NFNLGRP_CONNTRACK_DESTROY`, `NFNLGRP_CONNTRACK_EXP_NEW`, plus 6 more
- `nfnl_batch_attributes` with 3 entries, including `NFNL_BATCH_UNSPEC`, `NFNL_BATCH_GENID`, `__NFNL_BATCH_MAX`

Representative macros and constants:
- `NFNLGRP_NONE` = `NFNLGRP_NONE`
- `NFNLGRP_CONNTRACK_NEW` = `NFNLGRP_CONNTRACK_NEW`
- `NFNLGRP_CONNTRACK_UPDATE` = `NFNLGRP_CONNTRACK_UPDATE`
- `NFNLGRP_CONNTRACK_DESTROY` = `NFNLGRP_CONNTRACK_DESTROY`
- `NFNLGRP_CONNTRACK_EXP_NEW` = `NFNLGRP_CONNTRACK_EXP_NEW`
- `NFNLGRP_CONNTRACK_EXP_UPDATE` = `NFNLGRP_CONNTRACK_EXP_UPDATE`
- `NFNLGRP_CONNTRACK_EXP_DESTROY` = `NFNLGRP_CONNTRACK_EXP_DESTROY`
- `NFNLGRP_NFTABLES` = `NFNLGRP_NFTABLES`
- Plus 23 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/netfilter/nfnetlink_compat.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink.h_research.md` and leaves checklist state unchanged.
