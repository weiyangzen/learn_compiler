# Research: sources/linux/net/devlink/netlink_gen.c

## Purpose
`netlink_gen.c` is generated kernel-side Generic Netlink glue for the devlink family. It translates the YAML devlink netlink specification into attribute validation policies and the `genl_split_ops` dispatch table used by the runtime family registration code. The file is not business logic; it is the ABI contract layer that decides which attributes are accepted for each command and which hand-written handler is called.

## Important APIs/Data Structures
- `devlink_nl_ops[75]` is the central generated command table. Each entry binds a `DEVLINK_CMD_*` command to `doit` or `dumpit` callbacks, optional `pre_doit`/`post_doit` hooks, an `nla_policy`, `maxattr`, validation mode, and capability flags.
- Per-command `static const struct nla_policy ..._nl_policy[]` arrays validate request attributes before hand-written handlers see them.
- Exported nested policies include `devlink_dl_port_function_nl_policy`, `devlink_dl_rate_tc_bws_nl_policy`, and `devlink_dl_selftest_id_nl_policy`.
- `devlink_attr_param_type_validate()` validates sparse parameter type enum values used by param-related policy.
- `devlink_attr_index_range` constrains `DEVLINK_ATTR_INDEX` to a full unsigned 32-bit range.

## Control Flow
Generic Netlink receives a devlink command, matches it against `devlink_nl_ops`, validates attributes through the listed policy, optionally runs a devlink pre-hook, invokes the referenced handler, then runs the post-hook. Do and dump forms are represented by separate split ops entries where needed. Device-scoped commands generally use `devlink_nl_pre_doit`, port-scoped commands use `devlink_nl_pre_doit_port` or `devlink_nl_pre_doit_port_optional`, and reload-like commands that need stronger locking use `devlink_nl_pre_doit_dev_lock`.

The source contains policies and ops for the files in this work item: ports, shared buffers, resources, params, regions, and rates. It also includes unrelated devlink surfaces such as eswitch, dpipe, health, traps, linecards, selftests, flash, and notify filters because the generated table covers the whole family.

## Dependencies
- Includes `<net/netlink.h>`, `<net/genetlink.h>`, `netlink_gen.h`, and `<uapi/linux/devlink.h>`.
- Depends on hand-written handlers declared in `netlink_gen.h`, such as `devlink_nl_port_get_doit()`, `devlink_nl_param_set_doit()`, `devlink_nl_region_read_dumpit()`, and `devlink_nl_rate_new_doit()`.
- Depends on kernel netlink validation helpers such as `NLA_POLICY_MAX`, `NLA_POLICY_RANGE`, `NLA_POLICY_BITFIELD32`, `NLA_POLICY_NESTED`, and `NLA_POLICY_FULL_RANGE`.

## Integration Points
- The generated `devlink_nl_ops` table is consumed by devlink family registration code outside this file.
- Nested policies are used both by this generated file and by hand-written code parsing nested payloads, notably rate TC bandwidth and port function attributes.
- Policies encode user ABI expectations for `uapi/linux/devlink.h` constants and must stay synchronized with `Documentation/netlink/specs/devlink.yaml`.

## Risks
- This file is generated and should not be manually edited; changes belong in the YAML spec and regeneration path.
- A policy mismatch can reject valid user space requests or admit malformed attributes into hand-written handlers.
- The `GENL_DONT_VALIDATE_STRICT` and `GENL_DONT_VALIDATE_DUMP` choices preserve compatibility, but any accidental tightening can break existing tools.
- Handler declarations must remain synchronized with `netlink_gen.h`; stale generated output would fail builds or dispatch commands incorrectly.

## Test/Build Signals
- Build signals include successful compilation of the devlink netlink family and no unresolved handler symbols from `devlink_nl_ops`.
- Runtime smoke signals are `devlink` CLI get/dump/set commands reaching the expected handler and returning validation errors for malformed attributes.
- Regeneration signal is a clean `tools/net/ynl/ynl-regen.sh` run from `Documentation/netlink/specs/devlink.yaml` with no local manual deltas.
