# Research: sources/linux/net/core/netdev-genl-gen.c

## Purpose

`netdev-genl-gen.c` is auto-generated Generic Netlink glue for the `netdev` family. It defines attribute validation policies, command operation tables, multicast groups, per-socket private callbacks, and the `genl_family` descriptor used to register the family.

## Important APIs/Data Structures

- Range validators constrain page-pool IDs, page-pool ifindexes, and NAPI deferred-hard-IRQ values.
- Common nested policies describe lease, page-pool-info, and queue-id attributes.
- Per-command policies validate `NETDEV_CMD_DEV_GET`, page-pool get/stats, queue get, NAPI get/set, qstats dump, DMA-BUF bind RX/TX, and queue create requests.
- `netdev_nl_ops[]` maps netdev commands to declared `netdev_nl_*_doit` and `netdev_nl_*_dumpit` handlers.
- `netdev_nl_mcgrps[]` defines `"mgmt"` and `"page-pool"` multicast groups.
- `netdev_nl_family` sets family name/version, namespace support, parallel operation support, split operations, multicast groups, module ownership, and `struct netdev_nl_sock` private storage hooks.

## Control Flow

Generic Netlink validates a received request against the policy attached to the matching `genl_split_ops` entry, checks command flags such as dump/do capability and admin permission, and dispatches to the hand-written handler. Dump operations use entries with `.dumpit`; single-request operations use `.doit`. The family-level socket private callbacks wrap `netdev_nl_sock_priv_init()` and `netdev_nl_sock_priv_destroy()`.

Conditional compilation includes page-pool and page-pool stats commands only when `CONFIG_PAGE_POOL` or `CONFIG_PAGE_POOL_STATS` are enabled.

## Dependencies

The file depends on netlink and Generic Netlink core APIs, `uapi/linux/netdev.h` command/attribute constants, and netdev netlink private definitions. The actual command behavior depends on handlers declared in `netdev-genl-gen.h` and implemented outside this generated file.

## Integration Points

It is the dispatch contract between user space YNL/Generic Netlink clients and the netdev netlink implementation. It integrates with net namespace routing through `.netnsok = true`, allows parallel command execution through `.parallel_ops = true`, and exposes multicast notification channels for management and page-pool events.

## Risks

Manual edits are unsafe because the file is generated from the YAML spec. Incorrect policy ranges or max attributes can reject valid requests or accept malformed ones. Parallel operation support pushes locking requirements into command handlers. Admin permission flags must remain aligned with operations that mutate kernel state.

## Test/Build Signals

Build signals include matching handler prototypes and successful compilation under feature combinations with and without page-pool support. Runtime signals include family registration, policy validation failures for malformed attributes, successful dumps for supported commands, and multicast group availability. Regeneration should be done with `tools/net/ynl/ynl-regen.sh`.
