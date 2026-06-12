# Research: sources/linux/include/uapi/linux/genetlink.h

## Purpose
This header defines the Generic Netlink base message header, controller family constants, and controller command/attribute IDs. It is the public ABI for discovering generic netlink families, operations, multicast groups, and policies.

## Important APIs and Data Structures
`struct genlmsghdr` carries a generic netlink command, version, and reserved field after the netlink header. `GENL_NAMSIZ`, `GENL_MIN_ID`, `GENL_MAX_ID`, `GENL_ID_CTRL`, and `GENL_START_ALLOC` define family naming and ID ranges. `CTRL_CMD_*`, `CTRL_ATTR_*`, `CTRL_ATTR_OP_*`, `CTRL_ATTR_MCAST_GRP_*`, and `CTRL_ATTR_POLICY_*` enums describe controller discovery messages.

## Control Flow
Callers send a netlink message with `GENL_HDRLEN` and a controller command such as family lookup or dump. The kernel replies with controller attributes describing family IDs, names, versions, operations, multicast groups, and optional policy data.

## Dependencies
It includes `<linux/types.h>` and `<linux/netlink.h>` for UAPI integer types, netlink alignment, and base netlink message definitions.

## Integration Points
Every Generic Netlink family uses this header indirectly because user space must discover family IDs through `GENL_ID_CTRL` before sending family-specific commands. It integrates with policy dump support and multicast group subscription setup.

## Risks
Family names are capped by `GENL_NAMSIZ`, and family IDs are dynamically allocated after `GENL_START_ALLOC`, so user space must not hard-code dynamic IDs. Attribute parsing must tolerate unknown future controller attributes.

## Test and Build Signals
Build signals are UAPI include tests and tools using generic netlink sockets. Runtime signals include successful controller family dumps, family-name lookups, operation capability discovery, and multicast group enumeration.
