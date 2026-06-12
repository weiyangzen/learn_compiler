# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_hook.h

## Purpose
`nfnetlink_hook.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NFNL_HOOK_H_` protects a header with 84 source lines, 0 direct includes, 4 exported macros, 6 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFNLA` (4).

Key structs/unions:
- None declared in this header.

Key enums:
- `nfnl_hook_msg_types` with 2 entries, including `NFNL_MSG_HOOK_GET`, `NFNL_MSG_HOOK_MAX`
- `nfnl_hook_attributes` with 8 entries, including `NFNLA_HOOK_UNSPEC`, `NFNLA_HOOK_HOOKNUM`, `NFNLA_HOOK_PRIORITY`, `NFNLA_HOOK_DEV`, `NFNLA_HOOK_FUNCTION_NAME`, plus 3 more
- `nfnl_hook_chain_info_attributes` with 4 entries, including `NFNLA_HOOK_INFO_UNSPEC`, `NFNLA_HOOK_INFO_DESC`, `NFNLA_HOOK_INFO_TYPE`, `__NFNLA_HOOK_INFO_MAX`
- `nfnl_hook_chain_desc_attributes` with 5 entries, including `NFNLA_CHAIN_UNSPEC`, `NFNLA_CHAIN_TABLE`, `NFNLA_CHAIN_FAMILY`, `NFNLA_CHAIN_NAME`, `__NFNLA_CHAIN_MAX`
- `nfnl_hook_chaintype` with 3 entries, including `NFNL_HOOK_TYPE_NFTABLES`, `NFNL_HOOK_TYPE_BPF`, `NFNL_HOOK_TYPE_NFT_FLOWTABLE`
- `nfnl_hook_bpf_attributes` with 3 entries, including `NFNLA_HOOK_BPF_UNSPEC`, `NFNLA_HOOK_BPF_ID`, `__NFNLA_HOOK_BPF_MAX`

Representative macros and constants:
- `NFNLA_HOOK_MAX` = `(__NFNLA_HOOK_MAX - 1)`
- `NFNLA_HOOK_INFO_MAX` = `(__NFNLA_HOOK_INFO_MAX - 1)`
- `NFNLA_CHAIN_MAX` = `(__NFNLA_CHAIN_MAX - 1)`
- `NFNLA_HOOK_BPF_MAX` = `(__NFNLA_HOOK_BPF_MAX - 1)`

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_hook.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_hook.h_research.md` and leaves checklist state unchanged.
