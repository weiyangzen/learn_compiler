# Research: sources/linux/include/uapi/linux/netfilter_bridge.h

## Purpose
`netfilter_bridge.h` defines exported constants and structures for this Linux userspace ABI surface. It belongs to the bridge netfilter and ebtables UAPI and is consumed by ebtables userspace, bridge hook definitions, and bridge frame match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI__LINUX_BRIDGE_NETFILTER_H` protects a header with 45 source lines, 7 direct includes, 7 exported macros, 1 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NF` (7).

Key structs/unions:
- None declared in this header.

Key enums:
- `nf_br_hook_priorities` with 8 entries, including `NF_BR_PRI_FIRST`, `NF_BR_PRI_NAT_DST_BRIDGED`, `NF_BR_PRI_FILTER_BRIDGED`, `NF_BR_PRI_BRNF`, `NF_BR_PRI_NAT_DST_OTHER`, plus 3 more

Representative macros and constants:
- `NF_BR_PRE_ROUTING` = `0`
- `NF_BR_LOCAL_IN` = `1`
- `NF_BR_FORWARD` = `2`
- `NF_BR_LOCAL_OUT` = `3`
- `NF_BR_POST_ROUTING` = `4`
- `NF_BR_BROUTING` = `5`
- `NF_BR_NUMHOOKS` = `6`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<netinet/if_ether.h>	/* for __UAPI_DEF_ETHHDR if defined */`, `<linux/in.h>`, `<linux/netfilter.h>`, `<linux/if_ether.h>`, `<linux/if_vlan.h>`, `<linux/if_pppox.h>`, `<linux/typelimits.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `bridge netfilter and ebtables UAPI` consumers: rule-management tools include `netfilter_bridge.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_bridge.h_research.md` and leaves checklist state unchanged.
