# Research: sources/linux/net/mptcp/mptcp_pm_gen.c

## Purpose

`mptcp_pm_gen.c` is generated generic-netlink glue for the MPTCP path-manager family. It defines attribute policies and the operation table that routes netlink commands to path-manager handlers.

## Important APIs/Data Structures

- `mptcp_pm_address_nl_policy` validates nested endpoint address attributes.
- Command policies validate `ADD_ADDR`, `DEL_ADDR`, `GET_ADDR`, `FLUSH_ADDRS`, `SET_LIMITS`, `GET_LIMITS`, `SET_FLAGS`, `ANNOUNCE`, `REMOVE`, `SUBFLOW_CREATE`, and `SUBFLOW_DESTROY`.
- `mptcp_pm_nl_ops[11]` binds command IDs to doit/dumpit handlers declared in `mptcp_pm_gen.h`.
- Admin-changing commands carry `GENL_UNS_ADMIN_PERM`.

## Control Flow

The generic-netlink family references `mptcp_pm_nl_ops`. For each command, netlink core validates attributes against the command policy, checks admin permission when requested, then calls the matching handler such as `mptcp_pm_nl_add_addr_doit()` or `mptcp_pm_nl_set_limits_doit()`. The get-address command also supports dump iteration through `mptcp_pm_nl_get_addr_dumpit()`.

## Dependencies

The file depends on `net/netlink.h`, `net/genetlink.h`, `mptcp_pm_gen.h`, and UAPI definitions in `uapi/linux/mptcp_pm.h`. It is generated from `Documentation/netlink/specs/mptcp_pm.yaml`.

## Integration Points

`pm_kernel.c` implements the kernel path-manager handlers used by this table for endpoint and limit management. Other MPTCP path-manager code uses the same UAPI constants. Regeneration is expected through `tools/net/ynl/ynl-regen.sh`, not manual editing.

## Risks

Because this file is generated, manual changes can be lost or diverge from the YAML spec. Policy mismatches can reject valid user-space requests or allow malformed attributes into handlers. The `GENL_DONT_VALIDATE_STRICT` setting affects compatibility and validation behavior, so handlers still need semantic checks.

## Test/Build Signals

Build signals include successful compilation against current UAPI constants and handler prototypes. Runtime signals include `ip mptcp endpoint` and limit operations passing validation, permission failures for unprivileged mutation commands, and successful dump/get operations through the generic-netlink family.
