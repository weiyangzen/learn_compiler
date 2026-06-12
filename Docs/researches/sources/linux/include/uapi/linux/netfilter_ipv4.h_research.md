# Research: sources/linux/include/uapi/linux/netfilter_ipv4.h

## Purpose
`netfilter_ipv4.h` defines exported constants and structures for this Linux userspace ABI surface. It belongs to the IPv4 netfilter UAPI and is consumed by iptables IPv4 tables, IPv4 hook numbers, and xtables compatibility modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI__LINUX_IP_NETFILTER_H` protects a header with 54 source lines, 2 direct includes, 7 exported macros, 1 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NF` (6), `SO` (1).

Key structs/unions:
- None declared in this header.

Key enums:
- `nf_ip_hook_priorities` with 15 entries, including `NF_IP_PRI_FIRST`, `NF_IP_PRI_RAW_BEFORE_DEFRAG`, `NF_IP_PRI_CONNTRACK_DEFRAG`, `NF_IP_PRI_RAW`, `NF_IP_PRI_SELINUX_FIRST`, plus 10 more

Representative macros and constants:
- `NF_IP_PRE_ROUTING` = `0`
- `NF_IP_LOCAL_IN` = `1`
- `NF_IP_FORWARD` = `2`
- `NF_IP_LOCAL_OUT` = `3`
- `NF_IP_POST_ROUTING` = `4`
- `NF_IP_NUMHOOKS` = `5`
- `SO_ORIGINAL_DST` = `80`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/netfilter.h>`, `<linux/typelimits.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `IPv4 netfilter UAPI` consumers: rule-management tools include `netfilter_ipv4.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_ipv4.h_research.md` and leaves checklist state unchanged.
