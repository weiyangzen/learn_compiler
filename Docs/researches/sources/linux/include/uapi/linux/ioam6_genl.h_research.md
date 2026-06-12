# Research: sources/linux/include/uapi/linux/ioam6_genl.h

## Purpose
Defines the generic-netlink ABI for IOAM6 namespaces, schemas, events, and attributes.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IOAM6_GENL_H`, 7 object-like macros, 0 function-like macros, 0 named struct/union declarations, 4 enum declarations. Named structures/unions: none. Enum namespaces: `<anonymous>`, `<anonymous>`, `ioam6_event_type`, `ioam6_event_attr`. Function-like helper macros: none. Dominant constant families: `IOAM6_GENL` (3), `IOAM6_MAX` (1), `IOAM6_ATTR` (1), `IOAM6_CMD` (1), `IOAM6_EVENT` (1).

Representative constants and aliases:
- `IOAM6_GENL_NAME` = `"IOAM6"`
- `IOAM6_GENL_VERSION` = `0x1`
- `IOAM6_MAX_SCHEMA_DATA_LEN` = `(255 * 4)`
- `IOAM6_ATTR_MAX` = `(__IOAM6_ATTR_MAX - 1)`
- `IOAM6_CMD_MAX` = `(__IOAM6_CMD_MAX - 1)`
- `IOAM6_GENL_EV_GRP_NAME` = `"ioam6_events"`
- `IOAM6_EVENT_ATTR_MAX` = `(__IOAM6_EVENT_ATTR_MAX - 1)`

## Control Flow
User space sends IOAM6_CMD_* messages to IOAM6_GENL_NAME to add/delete/dump namespaces and schemas; multicast events report changes.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IOAM6 generic netlink family, IPv6 IOAM configuration tools, and event subscribers use this header.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Schema data length, namespace IDs, and event attribute interpretation must remain compatible across kernel and tool versions.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IOAM6 netlink selftests, iproute2 compatibility, event multicast tests, and policy validation are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
