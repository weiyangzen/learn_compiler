# Research: sources/linux/include/uapi/linux/nfc.h

## Purpose
`nfc.h` defines a userspace ABI for netlink-oriented kernel communication in this subsystem. It belongs to the NFC generic-netlink UAPI and is consumed by NFC userspace daemons/tools, generic netlink family operations, and kernel NFC device drivers. Because it is under `include/uapi`, its contents are part of the stable userspace/kernel contract rather than private kernel implementation detail.

## Important APIs/Data Structures
Guard `__LINUX_NFC_H` protects a header with 320 source lines, 2 direct includes, 62 exported macros, 3 enums, 2 structs/unions, and 0 typedef aliases. Dominant macro prefixes are `NFC` (57), `RAW` (5).

Key structs/unions:
- `sockaddr_nfc`
- `sockaddr_nfc_llcp`

Key enums:
- `nfc_commands` with 32 entries, including `NFC_CMD_UNSPEC`, `NFC_CMD_GET_DEVICE`, `NFC_CMD_DEV_UP`, `NFC_CMD_DEV_DOWN`, `NFC_CMD_DEP_LINK_UP`, plus 27 more
- `nfc_attrs` with 34 entries, including `NFC_ATTR_UNSPEC`, `NFC_ATTR_DEVICE_INDEX`, `NFC_ATTR_DEVICE_NAME`, `NFC_ATTR_PROTOCOLS`, `NFC_ATTR_TARGET_INDEX`, plus 29 more
- `nfc_sdp_attr` with 4 entries, including `NFC_SDP_ATTR_UNSPEC`, `NFC_SDP_ATTR_URI`, `NFC_SDP_ATTR_SAP`, `__NFC_SDP_ATTR_AFTER_LAST`

Representative macros and constants:
- `NFC_GENL_NAME` = `"nfc"`
- `NFC_GENL_VERSION` = `1`
- `NFC_GENL_MCAST_EVENT_NAME` = `"events"`
- `NFC_CMD_MAX` = `(__NFC_CMD_AFTER_LAST - 1)`
- `NFC_ATTR_MAX` = `(__NFC_ATTR_AFTER_LAST - 1)`
- `NFC_SDP_ATTR_MAX` = `(__NFC_SDP_ATTR_AFTER_LAST - 1)`
- `NFC_DEVICE_NAME_MAXSIZE` = `8`
- `NFC_NFCID1_MAXSIZE` = `10`
- Plus 54 more macros in the source header.

## Control Flow
Runtime behavior is driven by kernel handlers outside this header: userspace constructs netlink messages with these command and attribute numbers, the kernel dispatches by message type, and nested attributes select object-specific parse paths. This file supplies the numeric dispatch vocabulary rather than executable logic.

## Dependencies
Direct includes are `<linux/types.h>`, `<linux/socket.h>`. The semantic dependencies are netlink message framing, generic/routing netlink policy code, and userspace tools that map these numeric attributes to commands.

## Integration Points
Integrated through the NFC generic netlink family. Userspace daemons issue the commands and attributes defined here, and kernel NFC device/protocol code maps them to adapters, targets, links, and secure-element operations.

## Risks
The primary risk is ABI drift: renumbering constants, changing enum order, changing struct packing, or resizing fixed arrays can break already-built userspace. Structure fields are especially sensitive because UAPI layout depends on exact integer widths, padding, flexible arrays, and alignment across 32-bit and 64-bit builds. Enum append-only discipline matters because message types and attribute IDs are often used as array indexes or policy-table indexes in kernel parsers. Macro replacement text should be preserved, including aliases and bit masks, because user tools may compile against names rather than only numeric values.

## Test/Build Signals
Useful signals are headers_install or a kernel UAPI header export build that includes this file; a C preprocessing/compile probe from userspace with `-I sources/linux/include/uapi`; iproute2 or subsystem tool builds that consume the header; netlink policy/selftest coverage for command and attribute parsing. This worker only writes `Docs/researches/sources/linux/include/uapi/linux/nfc.h_research.md` and leaves checklist state unchanged.
