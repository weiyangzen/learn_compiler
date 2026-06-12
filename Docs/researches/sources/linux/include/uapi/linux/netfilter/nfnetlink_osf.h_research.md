# Research: sources/linux/include/uapi/linux/netfilter/nfnetlink_osf.h

## Purpose
`nfnetlink_osf.h` defines netlink message types, attributes, and small payload structures for one nfnetlink service family. It belongs to the nfnetlink subsystem UAPI and is consumed by nfnetlink sockets, libnetfilter_* userspace libraries, and kernel subsystem handlers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_NF_OSF_H` protects a header with 120 source lines, 3 direct includes, 12 exported macros, 4 enums, 5 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NF` (11), `MAXGENRELEN` (1).

Key structs/unions:
- `nf_osf_wc`
- `nf_osf_opt`
- `nf_osf_info`
- `nf_osf_user_finger`
- `nf_osf_nlmsg`

Key enums:
- `iana_options` with 12 entries, including `OSFOPT_EOL`, `OSFOPT_NOP`, `OSFOPT_MSS`, `OSFOPT_WSO`, `OSFOPT_SACKP`, plus 7 more
- `nf_osf_window_size_options` with 5 entries, including `OSF_WSS_PLAIN`, `OSF_WSS_MSS`, `OSF_WSS_MTU`, `OSF_WSS_MODULO`, `OSF_WSS_MAX`
- `nf_osf_attr_type` with 3 entries, including `OSF_ATTR_UNSPEC`, `OSF_ATTR_FINGER`, `OSF_ATTR_MAX`
- `nf_osf_msg_types` with 3 entries, including `OSF_MSG_ADD`, `OSF_MSG_REMOVE`, `OSF_MSG_MAX`

Representative macros and constants:
- `MAXGENRELEN` = `32`
- `NF_OSF_GENRE` = `(1 << 0)`
- `NF_OSF_TTL` = `(1 << 1)`
- `NF_OSF_LOG` = `(1 << 2)`
- `NF_OSF_INVERT` = `(1 << 3)`
- `NF_OSF_LOGLEVEL_ALL` = `0`
- `NF_OSF_LOGLEVEL_FIRST` = `1`
- `NF_OSF_LOGLEVEL_ALL_KNOWN` = `2`
- Plus 4 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/ip.h>`, `<linux/tcp.h>`. The semantic dependencies are the matching netfilter core implementation, userspace libraries/tools that marshal these UAPI payloads, and architecture-stable Linux integer types used in exported structures.

## Integration Points
Integrated through `nfnetlink subsystem UAPI` consumers: rule-management tools include `nfnetlink_osf.h` when constructing match, target, table, hook, verdict, counter, or netlink attribute payloads, while kernel modules validate the same structures when rules are inserted and later use the stored payloads during packet traversal.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values. For netfilter, malformed size/offset fields or stale revisioned payloads can lead to rejected rule loads or compatibility bugs between nftables, xtables, and kernel modules.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iptables/nftables/libnetfilter userspace builds that include the header; kernel netfilter selftests or packet-filter rule insertion tests that exercise the referenced match, target, table, or netlink family. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netfilter/nfnetlink_osf.h_research.md` and leaves checklist state unchanged.
