# Research: sources/linux/include/uapi/linux/netfilter_ipv4/ipt_ECN.h

## Purpose
`ipt_ECN.h` defines the userspace-visible option payload, flags, and constants for the `ipt_ECN` netfilter match or target extension. It belongs to the IPv4 netfilter UAPI and is consumed by iptables IPv4 tables, IPv4 hook numbers, and xtables compatibility modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_IPT_ECN_TARGET_H` protects a header with 34 source lines, 2 direct includes, 5 exported macros, 0 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `IPT` (5).

Key structs/unions:
- `ipt_ECN_info`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `IPT_ECN_IP_MASK` = `(~XT_DSCP_MASK)`
- `IPT_ECN_OP_SET_IP` = `0x01`
- `IPT_ECN_OP_SET_ECE` = `0x10`
- `IPT_ECN_OP_SET_CWR` = `0x20`
- `IPT_ECN_OP_MASK` = `0xce`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/netfilter/xt_DSCP.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `IPv4 netfilter UAPI` consumers: rule-management tools include `ipt_ECN.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_ipv4/ipt_ECN.h_research.md` and leaves checklist state unchanged.
