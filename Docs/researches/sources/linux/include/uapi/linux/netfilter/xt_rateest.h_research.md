# Research: sources/linux/include/uapi/linux/netfilter/xt_rateest.h

## Purpose
`xt_rateest.h` defines the userspace-visible option payload, flags, and constants for the `xt_rateest` netfilter match or target extension. It belongs to the x_tables extension ABI and is consumed by iptables/ip6tables/arptables/ebtables compatibility tooling and xtables kernel match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_XT_RATEEST_MATCH_H` protects a header with 39 source lines, 2 direct includes, 0 exported macros, 2 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are none.

Key structs/unions:
- `xt_rateest_match_info`

Key enums:
- `xt_rateest_match_flags` with 6 entries, including `XT_RATEEST_MATCH_INVERT`, `XT_RATEEST_MATCH_ABS`, `XT_RATEEST_MATCH_REL`, `XT_RATEEST_MATCH_DELTA`, `XT_RATEEST_MATCH_BPS`, plus 1 more
- `xt_rateest_match_mode` with 4 entries, including `XT_RATEEST_MATCH_NONE`, `XT_RATEEST_MATCH_EQ`, `XT_RATEEST_MATCH_LT`, `XT_RATEEST_MATCH_GT`

Representative macros and constants:
- No exported preprocessor constants were detected beyond the guard/include scaffolding.

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/if.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `x_tables extension ABI` consumers: rule-management tools include `xt_rateest.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/xt_rateest.h_research.md` and leaves checklist state unchanged.
