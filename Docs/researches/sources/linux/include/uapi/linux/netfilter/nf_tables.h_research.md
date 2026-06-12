# Research: sources/linux/include/uapi/linux/netfilter/nf_tables.h

## Purpose
`nf_tables.h` defines the large nftables netlink contract for tables, chains, rules, sets, expressions, objects, flowtables, tracing, and transactional generation events. It belongs to the nf_tables ruleset netlink ABI and is consumed by nftables userspace tools, libnftnl, netfilter core rule evaluation, and nfnetlink message dispatch. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_LINUX_NF_TABLES_H` protects a header with 2022 source lines, 0 direct includes, 117 exported macros, 115 enums, 0 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFTA` (68), `NFT` (48), `` (1).

Key structs/unions:
- None declared in this header.

Key enums:
- `nft_registers` with 22 entries, including `NFT_REG_VERDICT`, `NFT_REG_1`, `NFT_REG_2`, `NFT_REG_3`, `NFT_REG_4`, plus 17 more
- `nft_verdicts` with 5 entries, including `NFT_CONTINUE`, `NFT_BREAK`, `NFT_JUMP`, `NFT_GOTO`, `NFT_RETURN`
- `nf_tables_msg_types` with 35 entries, including `NFT_MSG_NEWTABLE`, `NFT_MSG_GETTABLE`, `NFT_MSG_DELTABLE`, `NFT_MSG_NEWCHAIN`, `NFT_MSG_GETCHAIN`, plus 30 more
- `nft_list_attributes` with 3 entries, including `NFTA_LIST_UNSPEC`, `NFTA_LIST_ELEM`, `__NFTA_LIST_MAX`
- `nft_hook_attributes` with 6 entries, including `NFTA_HOOK_UNSPEC`, `NFTA_HOOK_HOOKNUM`, `NFTA_HOOK_PRIORITY`, `NFTA_HOOK_DEV`, `NFTA_HOOK_DEVS`, plus 1 more
- `nft_table_flags` with 3 entries, including `NFT_TABLE_F_DORMANT`, `NFT_TABLE_F_OWNER`, `NFT_TABLE_F_PERSIST`

Representative macros and constants:
- `NFT_NAME_MAXLEN` = `256`
- `NFT_TABLE_MAXNAMELEN` = `NFT_NAME_MAXLEN`
- `NFT_CHAIN_MAXNAMELEN` = `NFT_NAME_MAXLEN`
- `NFT_SET_MAXNAMELEN` = `NFT_NAME_MAXLEN`
- `NFT_OBJ_MAXNAMELEN` = `NFT_NAME_MAXLEN`
- `NFT_USERDATA_MAXLEN` = `256`
- `NFT_OSF_MAXGENRELEN` = `16`
- `NFT_REG_MAX` = `(__NFT_REG_MAX - 1)`
- Plus 109 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
No direct `#include` dependencies are declared beyond the include guard. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nf_tables ruleset netlink ABI` consumers: rule-management tools include `nf_tables.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_tables.h_research.md` and leaves checklist state unchanged.
