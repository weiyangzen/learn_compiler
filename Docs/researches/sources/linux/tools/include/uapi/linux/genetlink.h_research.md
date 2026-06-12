# Research: sources/linux/tools/include/uapi/linux/genetlink.h

## Purpose

`genetlink.h` defines the Generic Netlink UAPI header, reserved family IDs, controller command IDs, controller attributes, and operation/multicast/policy attribute namespaces.

## Important APIs and Data Structures

The key structure is `struct genlmsghdr` with `cmd`, `version`, and `reserved`. Important constants are `GENL_NAMSIZ`, `GENL_MIN_ID`, `GENL_MAX_ID`, `GENL_HDRLEN`, command capability flags, reserved IDs (`GENL_ID_CTRL`, `GENL_START_ALLOC`), controller commands (`CTRL_CMD_*`), and attributes (`CTRL_ATTR_*`, `CTRL_ATTR_OP_*`, `CTRL_ATTR_MCAST_GRP_*`, `CTRL_ATTR_POLICY_*`).

## Control Flow

Generic Netlink messages are standard netlink messages whose payload begins with `genlmsghdr`. Userspace sends controller queries such as `GETFAMILY` to discover family IDs, versions, operations, multicast groups, and policies before sending family-specific commands.

## Dependencies

The header includes `<linux/types.h>` and `<linux/netlink.h>`, relying on netlink message alignment and minimum type constants.

## Integration Points

Generated and handwritten generic netlink families use this header for discovery. `netdev.h` is an example of a generated family-specific UAPI that sits on top of this infrastructure.

## Risks

Generic Netlink IDs are dynamic except reserved controller IDs, so clients must not hard-code family IDs. Attribute parsing must respect nested controller attributes and `GENL_HDRLEN` alignment.

## Test and Build Signals

Signals include controller family discovery working through `NETLINK_GENERIC`, correct parsing of operations and multicast groups, and successful policy dumps when `CTRL_CMD_GETPOLICY` is supported.
