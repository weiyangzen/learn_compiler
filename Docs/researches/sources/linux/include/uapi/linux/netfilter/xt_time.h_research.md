# Research: sources/linux/include/uapi/linux/netfilter/xt_time.h

## Purpose
`xt_time.h` defines the userspace-visible option payload, flags, and constants for the `xt_time` netfilter match or target extension. It belongs to the x_tables extension ABI and is consumed by iptables/ip6tables/arptables/ebtables compatibility tooling and xtables kernel match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_XT_TIME_H` protects a header with 33 source lines, 1 direct includes, 1 exported macros, 1 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `XT` (1).

Key structs/unions:
- `xt_time_info`

Key enums:
- `(anonymous enum)` with 6 entries, including `XT_TIME_LOCAL_TZ`, `XT_TIME_CONTIGUOUS`, `XT_TIME_ALL_MONTHDAYS`, `XT_TIME_ALL_WEEKDAYS`, `XT_TIME_MIN_DAYTIME`, plus 1 more

Representative macros and constants:
- `XT_TIME_ALL_FLAGS` = `(XT_TIME_LOCAL_TZ|XT_TIME_CONTIGUOUS)`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `x_tables extension ABI` consumers: rule-management tools include `xt_time.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/xt_time.h_research.md` and leaves checklist state unchanged.
