# Research: sources/linux/include/uapi/linux/netfilter/x_tables.h

## Purpose
`x_tables.h` defines exported constants and structures for this Linux userspace ABI surface. It belongs to the x_tables extension ABI and is consumed by iptables/ip6tables/arptables/ebtables compatibility tooling and xtables kernel match/target modules. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI_X_TABLES_H` protects a header with 188 source lines, 2 direct includes, 17 exported macros, 0 enums, 8 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `XT` (13), `xt` (2), `SET` (1), `ADD` (1).

Key structs/unions:
- `xt_entry_match`
- `xt_entry_target`
- `xt_standard_target`
- `xt_error_target`
- `xt_get_revision`
- `_xt_align`
- `xt_counters`
- `xt_counters_info`

Key enums:
- No enums are declared in this header.

Representative macros and constants:
- `XT_FUNCTION_MAXNAMELEN` = `30`
- `XT_EXTENSION_MAXNAMELEN` = `29`
- `XT_TABLE_MAXNAMELEN` = `32`
- `XT_TARGET_INIT(__name, __size)` = `\`
- `XT_CONTINUE` = `0xFFFFFFFF`
- `XT_RETURN` = `(-NF_REPEAT - 1)`
- `XT_ALIGN(s)` = `__ALIGN_KERNEL((s), __alignof__(struct _xt_align))`
- `XT_STANDARD_TARGET` = `""`
- Plus 9 more macros in the source header.

## Control Flow
There is no standalone runtime function body, but this header does export iterator-style macros. Those macros walk variable-length table entries or match records by advancing offsets, calling a caller-supplied function, and stopping on nonzero return, so compiler support must preserve pointer arithmetic and flexible-array layout assumptions.

## Dependencies
Direct includes are `<linux/const.h>`, `<linux/types.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `x_tables extension ABI` consumers: rule-management tools include `x_tables.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/x_tables.h_research.md` and leaves checklist state unchanged.
