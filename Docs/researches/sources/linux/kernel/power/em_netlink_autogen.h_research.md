# Research: sources/linux/kernel/power/em_netlink_autogen.h

## Purpose
`em_netlink_autogen.h` is the generated header for the Energy Model generic-netlink family. It exposes handler prototypes, multicast group IDs, and the family object to the hand-written netlink implementation.

## Important APIs/Data Structures
- Prototypes for `dev_energymodel_nl_get_perf_domains_doit()`, `dev_energymodel_nl_get_perf_domains_dumpit()`, and `dev_energymodel_nl_get_perf_table_doit()`.
- Anonymous enum defining `DEV_ENERGYMODEL_NLGRP_EVENT`.
- `extern struct genl_family dev_energymodel_nl_family`.

## Control Flow
The generated `.c` file includes this header to populate operation tables. `em_netlink.c` includes it to provide the declared handlers, register the family, and multicast events to the generated group ID.

## Dependencies
- Generic netlink and netlink headers for `struct sk_buff`, `struct genl_info`, `struct netlink_callback`, and `struct genl_family`.
- `uapi/linux/dev_energymodel.h` for family, command, and attribute constants.
- YNL generation from `Documentation/netlink/specs/dev-energymodel.yaml`.

## Integration Points
- Included directly by both `em_netlink.c` and `em_netlink_autogen.c`.
- The family declaration is the shared object registered at postcore init.
- Userspace-visible command IDs remain defined in UAPI, not in this header.

## Risks
- Manual modification can desynchronize prototypes or group IDs from generated ops.
- Adding commands in YAML requires regenerating both this header and the companion `.c` file.

## Test/Build Signals
- Build failures will catch prototype mismatches between generated ops and hand-written handlers.
- Regeneration should keep this file consistent with the YAML spec and UAPI header.
- Netlink runtime tests should confirm the event group index matches multicast calls.
