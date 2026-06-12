# Research: sources/linux/include/uapi/linux/netlink_diag.h

## Purpose
`netlink_diag.h` defines a userspace ABI for netlink-oriented kernel communication in this subsystem. It belongs to the netlink socket diagnostic ABI and is consumed by sock_diag, ss/netlink diagnostic tools, and kernel netlink socket introspection. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI__NETLINK_DIAG_H__` protects a header with 67 source lines, 1 direct includes, 12 exported macros, 1 enums, 3 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NDIAG` (11), `NETLINK` (1).

Key structs/unions:
- `netlink_diag_req`
- `netlink_diag_msg`
- `netlink_diag_ring`

Key enums:
- `(anonymous enum)` with 6 entries, including `NETLINK_DIAG_MEMINFO`, `NETLINK_DIAG_GROUPS`, `NETLINK_DIAG_RX_RING`, `NETLINK_DIAG_TX_RING`, `NETLINK_DIAG_FLAGS`, plus 1 more

Representative macros and constants:
- `NETLINK_DIAG_MAX` = `(__NETLINK_DIAG_MAX - 1)`
- `NDIAG_PROTO_ALL` = `((__u8) ~0)`
- `NDIAG_SHOW_MEMINFO` = `0x00000001`
- `NDIAG_SHOW_GROUPS` = `0x00000002`
- `NDIAG_SHOW_RING_CFG` = `0x00000004`
- `NDIAG_SHOW_FLAGS` = `0x00000008`
- `NDIAG_FLAG_CB_RUNNING` = `0x00000001`
- `NDIAG_FLAG_PKTINFO` = `0x00000002`
- Plus 4 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`. The semantic dependencies are netlink message framing, generic/routing netlink policy code, and userspace tools that map these numeric attributes to commands.

## Integration Points
Integrated wherever userspace and kernel code share `netlink_diag.h` as the exported Linux UAPI contract.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iproute2 or subsystem tool builds that consume the header; netlink policy/selftest coverage for command and attribute parsing. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netlink_diag.h_research.md` and leaves checklist state unchanged.
