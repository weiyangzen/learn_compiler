# Research: sources/linux/include/uapi/linux/if_team.h

## Purpose
Defines the generic-netlink ABI for team devices, including option, port, list, notification, and item namespaces.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IF_TEAM_H`, 4 object-like macros, 0 function-like macros, 0 named struct/union declarations, 6 enum declarations. Named structures/unions: none. Enum namespaces: `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`. Function-like helper macros: none. Dominant constant families: `TEAM_GENL` (3), `TEAM_STRING` (1).

Representative constants and aliases:
- `TEAM_GENL_NAME` = `"team"`
- `TEAM_GENL_VERSION` = `1`
- `TEAM_STRING_MAX_LEN` = `32`
- `TEAM_GENL_CHANGE_EVENT_MC_GRP_NAME` = `"change_event"`

## Control Flow
User space sends TEAM_CMD_* messages to TEAM_GENL_NAME, selecting team interface index/name and nested options or ports, while multicast notifications report changes.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
teamd/libteam, generic netlink, team netdevice driver, and users of TEAM_GENL_CHANGE_EVENT_MC_GRP_NAME depend on the enum values.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Nested list item indexes and option typing must remain consistent; string length limits apply to option and port names.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
teamd compatibility, generic-netlink policy validation, and team device add/remove/option selftests are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
