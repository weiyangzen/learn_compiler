# Research: sources/linux/kernel/power/em_netlink_autogen.c

## Purpose
`em_netlink_autogen.c` is generated generic-netlink boilerplate for the Energy Model userspace API. It defines attribute policies, operation tables, multicast groups, and the `dev_energymodel` family object.

## Important APIs/Data Structures
- `dev_energymodel_get_perf_domains_nl_policy[]` validates the optional/single performance-domain ID attribute for domain queries.
- `dev_energymodel_get_perf_table_nl_policy[]` validates performance-table domain ID requests.
- `dev_energymodel_nl_ops[]` binds commands to `doit` and `dumpit` handlers.
- `dev_energymodel_nl_mcgrps[]` defines the `"event"` multicast group.
- `dev_energymodel_nl_family` names and configures the generic-netlink family.

## Control Flow
Generic netlink dispatches `DEV_ENERGYMODEL_CMD_GET_PERF_DOMAINS` either to a direct `doit` handler or dump handler based on request type. `DEV_ENERGYMODEL_CMD_GET_PERF_TABLE` dispatches to the table `doit` handler with policy validation. The family is registered by `em_netlink.c`, after which generated ops route requests to the hand-written encoders.

## Dependencies
- Generated from `Documentation/netlink/specs/dev-energymodel.yaml` via YNL tooling.
- Includes generic netlink headers and `uapi/linux/dev_energymodel.h` command/attribute constants.
- Requires handler prototypes and family declaration from `em_netlink_autogen.h`.
- Uses `THIS_MODULE`, `ARRAY_SIZE`, and generic netlink split-ops infrastructure.

## Integration Points
- `em_netlink.c` supplies the command handlers and calls `genl_register_family()` on this family.
- Userspace netlink clients discover the family by `DEV_ENERGYMODEL_FAMILY_NAME`.
- Multicast notifications in `em_netlink.c` target `DEV_ENERGYMODEL_NLGRP_EVENT`.

## Risks
- The file is marked generated; manual edits can drift from the YAML spec and UAPI constants.
- Policy arrays only validate IDs currently; changes to nested attributes must be regenerated.
- `parallel_ops = true` means handlers must be safe under concurrent netlink operations.

## Test/Build Signals
- Build should verify generated command/attribute constants match the UAPI header.
- Netlink selftests should confirm family registration, policy rejection of malformed attributes, dump support, and event multicast group availability.
- Regeneration with `tools/net/ynl/ynl-regen.sh` should produce no unexpected diffs.
