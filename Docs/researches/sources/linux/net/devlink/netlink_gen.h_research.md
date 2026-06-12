# Research: sources/linux/net/devlink/netlink_gen.h

## Purpose
`netlink_gen.h` is the generated header for the devlink Generic Netlink binding. It exposes the generated policies and operation table, and declares the hand-written handler and pre/post hook functions that the generated operation table references.

## Important APIs/Data Structures
- `extern const struct genl_split_ops devlink_nl_ops[75]` declares the full devlink Generic Netlink split-ops table.
- `extern const struct nla_policy devlink_dl_port_function_nl_policy[...]`, `devlink_dl_rate_tc_bws_nl_policy[...]`, and `devlink_dl_selftest_id_nl_policy[...]` expose reusable nested policies.
- Pre/post hook declarations include `devlink_nl_pre_doit()`, `devlink_nl_pre_doit_port()`, `devlink_nl_pre_doit_port_optional()`, `devlink_nl_pre_doit_dev_lock()`, `devlink_nl_post_doit()`, and `devlink_nl_post_doit_dev_lock()`.
- Handler declarations cover all generated devlink commands, including port, shared buffer, resource, parameter, region, and rate commands.

## Control Flow
The header has no executable control flow. Its role is to let generated `netlink_gen.c` compile against handlers implemented across the devlink subsystem and to let family registration code reference `devlink_nl_ops`. At runtime, Generic Netlink dispatch follows the table declared here and defined in `netlink_gen.c`.

## Dependencies
- Includes `<net/netlink.h>`, `<net/genetlink.h>`, and `<uapi/linux/devlink.h>`.
- Depends on the generated source file for definitions.
- Depends on hand-written devlink source files for function implementations.

## Integration Points
- Included by generated netlink code and likely by central devlink family registration code.
- Bridges generated ABI artifacts with hand-written command handlers in files such as `port.c`, `param.c`, `rate.c`, `region.c`, `resource.c`, and `sb.c`.
- The header guard `_LINUX_DEVLINK_GEN_H` prevents duplicate declarations.

## Risks
- Manual edits are fragile because the file is generated from `Documentation/netlink/specs/devlink.yaml`.
- Array size and prototype drift between this header, `netlink_gen.c`, and handler implementations causes compile-time failures.
- Adding a handler in hand-written code without updating the YAML/generated header will not expose it through Generic Netlink.

## Test/Build Signals
- Primary signal is a clean kernel build with no missing prototypes or conflicting type warnings for devlink handlers.
- Generated consistency can be checked by rerunning `tools/net/ynl/ynl-regen.sh` and confirming no unexpected diff.
- Runtime behavior is indirectly covered by any devlink Generic Netlink command exercising the declared ops table.
