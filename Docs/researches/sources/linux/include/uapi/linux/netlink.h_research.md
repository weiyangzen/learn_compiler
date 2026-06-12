# Research: sources/linux/include/uapi/linux/netlink.h

## Purpose
`netlink.h` defines a userspace ABI for netlink-oriented kernel communication in this subsystem. It belongs to the generic netlink socket ABI and is consumed by AF_NETLINK sockets, rtnetlink/generic-netlink users, and kernel netlink families. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `_UAPI__LINUX_NETLINK_H` protects a header with 383 source lines, 3 direct includes, 78 exported macros, 5 enums, 8 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NETLINK` (35), `NLM` (18), `NLMSG` (14), `NLA` (6), `NL` (3), `MAX` (1).

Key structs/unions:
- `sockaddr_nl`
- `nlmsghdr`
- `nlmsgerr`
- `nl_pktinfo`
- `nl_mmap_req`
- `nl_mmap_hdr`
- `nlattr`
- `nla_bitfield32`

Key enums:
- `nlmsgerr_attrs` with 9 entries, including `NLMSGERR_ATTR_UNUSED`, `NLMSGERR_ATTR_MSG`, `NLMSGERR_ATTR_OFFS`, `NLMSGERR_ATTR_COOKIE`, `NLMSGERR_ATTR_POLICY`, plus 4 more
- `nl_mmap_status` with 5 entries, including `NL_MMAP_STATUS_UNUSED`, `NL_MMAP_STATUS_RESERVED`, `NL_MMAP_STATUS_VALID`, `NL_MMAP_STATUS_COPY`, `NL_MMAP_STATUS_SKIP`
- `(anonymous enum)` with 2 entries, including `NETLINK_UNCONNECTED`, `NETLINK_CONNECTED`
- `netlink_attribute_type` with 18 entries, including `NL_ATTR_TYPE_INVALID`, `NL_ATTR_TYPE_FLAG`, `NL_ATTR_TYPE_U8`, `NL_ATTR_TYPE_U16`, `NL_ATTR_TYPE_U32`, plus 13 more
- `netlink_policy_type_attr` with 15 entries, including `NL_POLICY_TYPE_ATTR_UNSPEC`, `NL_POLICY_TYPE_ATTR_TYPE`, `NL_POLICY_TYPE_ATTR_MIN_VALUE_S`, `NL_POLICY_TYPE_ATTR_MAX_VALUE_S`, `NL_POLICY_TYPE_ATTR_MIN_VALUE_U`, plus 10 more

Representative macros and constants:
- `NETLINK_ROUTE` = `0`
- `NETLINK_UNUSED` = `1`
- `NETLINK_USERSOCK` = `2`
- `NETLINK_FIREWALL` = `3`
- `NETLINK_SOCK_DIAG` = `4`
- `NETLINK_NFLOG` = `5`
- `NETLINK_XFRM` = `6`
- `NETLINK_SELINUX` = `7`
- Plus 70 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/const.h>`, `<linux/socket.h> /* for __kernel_sa_family_t */`, `<linux/types.h>`. The semantic dependencies are netlink message framing, generic/routing netlink policy code, and userspace tools that map these numeric attributes to commands.

## Integration Points
Integrated wherever userspace and kernel code share `netlink.h` as the exported Linux UAPI contract.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iproute2 or subsystem tool builds that consume the header; netlink policy/selftest coverage for command and attribute parsing. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/netlink.h_research.md` and leaves checklist state unchanged.
