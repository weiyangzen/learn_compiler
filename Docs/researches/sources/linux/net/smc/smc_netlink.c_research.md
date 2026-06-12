# Research: sources/linux/net/smc/smc_netlink.c

## Purpose

`smc_netlink.c` registers the SMC generic netlink family and maps SMC netlink commands to dump and administration handlers. It is the command routing layer for SMC system information, link groups, devices, statistics, user EIDs, SEID control, and handshake limitation control.

## Important APIs/data structures

- `smc_gen_ueid_policy` validates UEID table attributes for add/remove commands.
- `smc_gen_nl_ops` lists every generic netlink command, its permissions, and handler function.
- `smc_gen_nl_policy` rejects unknown top-level attributes.
- `smc_gen_nl_family` defines family name, version, namespace support, operation table, and reserved operation range.
- Lifecycle functions are `smc_nl_init()` and `smc_nl_exit()`.

## Control flow

Initialization calls `genl_register_family()` for `smc_gen_nl_family`. The generic netlink core then dispatches dump commands such as system info, SMC-R/SMC-D link groups, links, devices, and statistics to their registered `dumpit` handlers. Administrative commands for UEID, SEID, and handshake limitation use `GENL_ADMIN_PERM` and dispatch through `doit` handlers. Exit unregisters the family.

## Dependencies

This file depends on generic netlink, netlink policies, Linux SMC UAPI constants, and internal headers `smc_core.h`, `smc_ism.h`, `smc_ib.h`, `smc_clc.h`, `smc_stats.h`, and `smc_netlink.h`.

## Integration points

- Handlers implemented in `smc_core.c`: system info, SMC-R link groups/links, and SMC-D link groups.
- Handlers implemented in `smc_ism.c` and `smc_ib.c`: SMC-D and SMC-R device dumps.
- Handlers implemented in stats and CLC-related code outside this listed set: stats, fallback stats, UEID, SEID, and handshake limitation control.
- `smc_gen_nl_family` is used by dump handlers when constructing generic netlink messages.

## Risks

- Command ordering affects `resv_start_op`; new commands must be added carefully to preserve compatibility.
- UEID policy limits strings to `SMC_MAX_EID_LEN`; callers must not rely on implicit null termination beyond policy behavior.
- Many dump commands are intentionally unprivileged, so handlers must avoid leaking unsafe data or racing into invalid state.
- The top-level policy rejects attribute id `SMC_CMD_MAX_ATTR`, so command-specific policies must be attached where attributes are expected.

## Test/build signals

- Build should catch missing handler declarations from core, IB, ISM, CLC, and stats code.
- Runtime tests should register and query the generic netlink family, then exercise each dump command.
- Permission tests should confirm admin-only commands reject unprivileged users while dump commands remain accessible.
