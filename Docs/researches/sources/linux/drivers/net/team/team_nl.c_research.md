# Research: sources/linux/drivers/net/team/team_nl.c

## Purpose
`team_nl.c` is generated generic-netlink support data for the team driver. It defines netlink attribute validation policies and the command operation table consumed by `team_core.c` when registering the team generic netlink family.

## Important APIs/data structures
The exported constants are `team_attr_option_nl_policy[]`, `team_item_option_nl_policy[]`, `team_nl_policy[]`, and `team_nl_ops[]`. The policies describe nested option attributes including option name, changed flag, type, binary data, removed flag, per-port ifindex, and array index.

The `team_nl_ops` table maps `TEAM_CMD_NOOP`, `TEAM_CMD_OPTIONS_SET`, `TEAM_CMD_OPTIONS_GET`, and `TEAM_CMD_PORT_LIST_GET` to doit handlers implemented in `team_core.c`. The set/get/list operations carry `GENL_ADMIN_PERM`.

## Control flow
There is no dynamic control flow beyond static table initialization. During module initialization, `team_core.c` assigns `team_nl_ops`, `team_nl_policy`, and their array sizes to the generic netlink family. At request time, generic netlink uses these tables to validate attributes and dispatch to the core handlers.

## Dependencies
The file depends on `<net/netlink.h>`, `<net/genetlink.h>`, generated declarations from `team_nl.h`, and UAPI constants from `<uapi/linux/if_team.h>`. It is generated from `Documentation/netlink/specs/team.yaml`, as noted in the file header.

## Integration points
The primary integration point is `team_core.c`, which declares the family using these policies and operation tables and implements the referenced doit functions. Userspace tools using the team netlink API depend on these policies matching `if_team.h` and the YAML spec.

## Risks
Because this file is generated, manual edits can be lost or can diverge from the YAML specification. Policy drift can break userspace ABI validation, especially nested option arrays and binary/string data handling. Changing command permissions can accidentally expose configuration operations without admin checks or block legitimate management tools.

## Test/build signals
Build signals include successful linking with `team_core.c` handlers and no array bound mismatches against UAPI max constants. Runtime validation should exercise noop, option set, option get, and port-list get commands with valid and invalid nested attributes, including missing required fields, oversized strings, bool flags, per-port options, and array-indexed options.
