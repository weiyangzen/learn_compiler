# Research: sources/linux/fs/lockd/netlink.c

## Purpose
`netlink.c` is generated generic-netlink registration code for lockd. It exposes administrative server get/set commands described by `Documentation/netlink/specs/lockd.yaml`.

## Important APIs/Data Structures
The file defines `lockd_server_set_nl_policy[]` for gracetime, TCP port, and UDP port attributes. `lockd_nl_ops[]` registers `LOCKD_CMD_SERVER_SET` and `LOCKD_CMD_SERVER_GET`. The exported object is `struct genl_family lockd_nl_family`.

## Control Flow
Generic netlink dispatch validates attributes against the policy, enforces `GENL_ADMIN_PERM` for server set, and calls `lockd_nl_server_set_doit()` or `lockd_nl_server_get_doit()`. The family is marked network-namespace aware and permits parallel operations.

## Dependencies
The file depends on netlink and generic-netlink kernel APIs, generated declarations in `netlink.h`, and UAPI constants in `<uapi/linux/lockd_netlink.h>`. The doit handlers are implemented outside this generated file.

## Integration Points
Lockd module init registers `lockd_nl_family` elsewhere in the lockd code. The handlers update or report per-net lockd server configuration such as grace time and ports, which is stored in `struct lockd_net`.

## Risks
This file is generated and should not be edited manually. Attribute policy bounds must match UAPI definitions. Incorrect permissions on `SERVER_SET` could allow unprivileged lockd reconfiguration. Parallel ops require handlers to provide their own synchronization.

## Test/Build Signals
Signals include successful lockd generic-netlink family registration, admin-only set command behavior, get command responses per network namespace, and regeneration consistency from the YAML spec.
