# Research: sources/linux/include/uapi/linux/netfilter_arp/arpt_mangle.h

## Purpose
`arpt_mangle.h` defines the userspace-visible option payload, flags, and constants for the `arpt_mangle` netfilter match or target extension. It belongs to the ARP netfilter UAPI and is consumed by arptables userspace, ARP hook definitions, and arptables kernel table modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_ARPT_MANGLE_H` protects a header with 27 source lines, 1 direct includes, 6 exported macros, 0 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `ARPT` (6).

Key structs/unions:
- `arpt_mangle`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `ARPT_MANGLE_ADDR_LEN_MAX` = `sizeof(struct in_addr)`
- `ARPT_MANGLE_SDEV` = `0x01`
- `ARPT_MANGLE_TDEV` = `0x02`
- `ARPT_MANGLE_SIP` = `0x04`
- `ARPT_MANGLE_TIP` = `0x08`
- `ARPT_MANGLE_MASK` = `0x0f`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
Direct includes are `<linux/netfilter_arp/arp_tables.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `ARP netfilter UAPI` consumers: rule-management tools include `arpt_mangle.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_arp/arpt_mangle.h_research.md` and leaves checklist state unchanged.
