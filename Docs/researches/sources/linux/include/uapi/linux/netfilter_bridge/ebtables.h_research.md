# Research: sources/linux/include/uapi/linux/netfilter_bridge/ebtables.h

## Purpose
`ebtables.h` defines table entries, replacement payloads, counters, hook entry points, and traversal helpers for a legacy packet-filter table family. It belongs to the bridge netfilter and ebtables UAPI and is consumed by ebtables userspace, bridge hook definitions, and bridge frame match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI__LINUX_BRIDGE_EFF_H` protects a header with 287 source lines, 3 direct includes, 37 exported macros, 0 enums, 9 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `EBT` (36), `NUM` (1).

Key structs/unions:
- `ebt_counter`
- `ebt_replace`
- `ebt_replace_kernel`
- `ebt_entries`
- `ebt_entry_match`
- `ebt_entry_watcher`
- `ebt_entry_target`
- `ebt_standard_target`
- `ebt_entry`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `EBT_TABLE_MAXNAMELEN` = `32`
- `EBT_CHAIN_MAXNAMELEN` = `EBT_TABLE_MAXNAMELEN`
- `EBT_FUNCTION_MAXNAMELEN` = `EBT_TABLE_MAXNAMELEN`
- `EBT_EXTENSION_MAXNAMELEN` = `31`
- `EBT_ACCEPT` = `-1`
- `EBT_DROP` = `-2`
- `EBT_CONTINUE` = `-3`
- `EBT_RETURN` = `-4`
- Plus 29 more macros in the source header.

## Control Flow
There is no standalone runtime function body, but this header does export iterator-style macros. Those macros walk variable-length table entries or match records by advancing offsets, calling a caller-supplied function, and stopping on nonzero return, so compiler support must preserve pointer arithmetic and flexible-array layout assumptions.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/if.h>`, `<linux/netfilter_bridge.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `bridge netfilter and ebtables UAPI` consumers: rule-management tools include `ebtables.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter_bridge/ebtables.h_research.md` and leaves checklist state unchanged.
