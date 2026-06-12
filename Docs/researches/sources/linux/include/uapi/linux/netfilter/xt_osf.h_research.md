# Research: sources/linux/include/uapi/linux/netfilter/xt_osf.h

## Purpose
`xt_osf.h` defines the userspace-visible option payload, flags, and constants for the `xt_osf` netfilter match or target extension. It belongs to the x_tables extension ABI and is consumed by iptables/ip6tables/arptables/ebtables compatibility tooling and xtables kernel match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_XT_OSF_H` protects a header with 37 source lines, 2 direct includes, 19 exported macros, 0 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `XT` (10), `xt` (9).

Key structs/unions:
- None declared in this header.

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `XT_OSF_GENRE` = `NF_OSF_GENRE`
- `XT_OSF_INVERT` = `NF_OSF_INVERT`
- `XT_OSF_TTL` = `NF_OSF_TTL`
- `XT_OSF_LOG` = `NF_OSF_LOG`
- `XT_OSF_LOGLEVEL_ALL` = `NF_OSF_LOGLEVEL_ALL`
- `XT_OSF_LOGLEVEL_FIRST` = `NF_OSF_LOGLEVEL_FIRST`
- `XT_OSF_LOGLEVEL_ALL_KNOWN` = `NF_OSF_LOGLEVEL_ALL_KNOWN`
- `XT_OSF_TTL_TRUE` = `NF_OSF_TTL_TRUE`
- Plus 11 more macros in the source header.

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/netfilter/nfnetlink_osf.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `x_tables extension ABI` consumers: rule-management tools include `xt_osf.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/xt_osf.h_research.md` and leaves checklist state unchanged.
