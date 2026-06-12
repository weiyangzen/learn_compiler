# Research: sources/linux/include/uapi/linux/netfilter_ipv6/ip6_tables.h

## Purpose
`ip6_tables.h` defines table entries, replacement payloads, counters, hook entry points, and traversal helpers for a legacy packet-filter table family. It belongs to the IPv6 netfilter UAPI and is consumed by ip6tables tables, IPv6 hook numbers, and IPv6-specific xtables modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_IP6_TABLES_H` protects a header with 272 source lines, 6 direct includes, 54 exported macros, 0 enums, 8 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `IP6T` (42), `ip6t` (12).

Key structs/unions:
- `ip6t_ip6`
- `ip6t_entry`
- `ip6t_standard`
- `ip6t_error`
- `ip6t_icmp`
- `ip6t_getinfo`
- `ip6t_replace`
- `ip6t_get_entries`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `IP6T_FUNCTION_MAXNAMELEN` = `XT_FUNCTION_MAXNAMELEN`
- `IP6T_TABLE_MAXNAMELEN` = `XT_TABLE_MAXNAMELEN`
- `ip6t_match` = `xt_match`
- `ip6t_target` = `xt_target`
- `ip6t_table` = `xt_table`
- `ip6t_get_revision` = `xt_get_revision`
- `ip6t_entry_match` = `xt_entry_match`
- `ip6t_entry_target` = `xt_entry_target`
- Plus 46 more macros in the source header.

## Control Flow
There is no standalone runtime function body, but this header does export iterator-style macros. Those macros walk variable-length table entries or match records by advancing offsets, calling a caller-supplied function, and stopping on nonzero return, so compiler support must preserve pointer arithmetic and flexible-array layout assumptions.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/compiler.h>`, `<linux/if.h>`, `<linux/netfilter_ipv6.h>`, `<linux/netfilter/x_tables.h>`, `<linux/netfilter/xt_tcpudp.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `IPv6 netfilter UAPI` consumers: rule-management tools include `ip6_tables.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_ipv6/ip6_tables.h_research.md` and leaves checklist state unchanged.
