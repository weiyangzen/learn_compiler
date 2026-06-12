# Research: sources/linux/include/uapi/linux/netfilter_ipv6/ip6t_LOG.h

## Purpose
`ip6t_LOG.h` defines the userspace-visible option payload, flags, and constants for the `ip6t_LOG` netfilter match or target extension. It belongs to the IPv6 netfilter UAPI and is consumed by ip6tables tables, IPv6 hook numbers, and IPv6-specific xtables modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_IP6T_LOG_H` protects a header with 20 source lines, 0 direct includes, 7 exported macros, 0 enums, 1 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `IP6T` (7).

Key structs/unions:
- `ip6t_log_info`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `IP6T_LOG_TCPSEQ` = `0x01`
- `IP6T_LOG_TCPOPT` = `0x02`
- `IP6T_LOG_IPOPT` = `0x04`
- `IP6T_LOG_UID` = `0x08`
- `IP6T_LOG_NFLOG` = `0x10`
- `IP6T_LOG_MACDECODE` = `0x20`
- `IP6T_LOG_MASK` = `0x2f`

## Control Flow
There is no runtime control flow in the header. Build-time behavior is limited to include guards, macro expansion, enum constant assignment, and C layout declarations that downstream users compile into packet-filter, protocol, or control-plane code.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `IPv6 netfilter UAPI` consumers: rule-management tools include `ip6t_LOG.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_ipv6/ip6t_LOG.h_research.md` and leaves checklist state unchanged.
