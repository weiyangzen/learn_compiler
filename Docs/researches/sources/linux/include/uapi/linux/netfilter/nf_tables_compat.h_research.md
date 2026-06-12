# Research: sources/linux/include/uapi/linux/netfilter/nf_tables_compat.h

## Purpose
`nf_tables_compat.h` defines exported constants and structures for this Linux userspace ABI surface. It belongs to the Linux UAPI header and is consumed by userspace programs and kernel implementation files that include this exported header. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFT_COMPAT_NFNETLINK_H_` protects a header with 39 source lines, 0 direct includes, 4 exported macros, 4 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFTA` (3), `NFT` (1).

Key structs/unions:
- None declared in this header.

Key enums:
- `nft_target_attributes` with 5 entries, including `NFTA_TARGET_UNSPEC`, `NFTA_TARGET_NAME`, `NFTA_TARGET_REV`, `NFTA_TARGET_INFO`, `__NFTA_TARGET_MAX`
- `nft_match_attributes` with 5 entries, including `NFTA_MATCH_UNSPEC`, `NFTA_MATCH_NAME`, `NFTA_MATCH_REV`, `NFTA_MATCH_INFO`, `__NFTA_MATCH_MAX`
- `(anonymous enum)` with 2 entries, including `NFNL_MSG_COMPAT_GET`, `NFNL_MSG_COMPAT_MAX`
- `(anonymous enum)` with 5 entries, including `NFTA_COMPAT_UNSPEC`, `NFTA_COMPAT_NAME`, `NFTA_COMPAT_REV`, `NFTA_COMPAT_TYPE`, `__NFTA_COMPAT_MAX`

Representative macros and constants:
- `NFTA_TARGET_MAX` = `(__NFTA_TARGET_MAX - 1)`
- `NFTA_MATCH_MAX` = `(__NFTA_MATCH_MAX - 1)`
- `NFT_COMPAT_NAME_MAX` = `32`
- `NFTA_COMPAT_MAX` = `(__NFTA_COMPAT_MAX - 1)`

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `Linux UAPI header` consumers: rule-management tools include `nf_tables_compat.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_tables_compat.h_research.md` and leaves checklist state unchanged.
