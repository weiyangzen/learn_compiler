# Research: sources/linux/include/uapi/linux/netfilter/xt_SYNPROXY.h

## Purpose
`xt_SYNPROXY.h` defines the userspace-visible option payload, flags, and constants for the `xt_SYNPROXY` netfilter match or target extension. It belongs to the x_tables extension ABI and is consumed by iptables/ip6tables/arptables/ebtables compatibility tooling and xtables kernel match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_XT_SYNPROXY_H` protects a header with 15 source lines, 1 direct includes, 6 exported macros, 0 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `XT` (5), `xt` (1).

Key structs/unions:
- None declared in this header.

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `XT_SYNPROXY_OPT_MSS` = `NF_SYNPROXY_OPT_MSS`
- `XT_SYNPROXY_OPT_WSCALE` = `NF_SYNPROXY_OPT_WSCALE`
- `XT_SYNPROXY_OPT_SACK_PERM` = `NF_SYNPROXY_OPT_SACK_PERM`
- `XT_SYNPROXY_OPT_TIMESTAMP` = `NF_SYNPROXY_OPT_TIMESTAMP`
- `XT_SYNPROXY_OPT_ECN` = `NF_SYNPROXY_OPT_ECN`
- `xt_synproxy_info` = `nf_synproxy_info`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/netfilter/nf_synproxy.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `x_tables extension ABI` consumers: rule-management tools include `xt_SYNPROXY.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/xt_SYNPROXY.h_research.md` and leaves checklist state unchanged.
