# Research: sources/linux/net/netlink/diag.c

## Purpose
`diag.c` implements SOCK_DIAG support for AF_NETLINK sockets, allowing userspace to dump netlink socket metadata, multicast memberships, memory info, and selected socket flags.

## Important APIs/data structures
- `sk_diag_fill()` builds `struct netlink_diag_msg` replies with family, type, protocol, state, inode, port ID, destination port/group, and socket cookie.
- `sk_diag_dump_groups()` emits `NETLINK_DIAG_GROUPS` using the socket multicast bitmap.
- `sk_diag_put_flags()` maps internal netlink socket state to `NDIAG_FLAG_*` bits.
- `netlink_diag_dump()` and `__netlink_diag_dump()` walk `nl_table[protocol].hash` and `mc_list` to emit all matching sockets.
- `netlink_diag_handler` registers the AF_NETLINK diagnostic dump handler with sock_diag.

## Control flow
The module registers its sock_diag handler at load time. Dump requests with `NLM_F_DUMP` start a netlink dump on `net->diag_nlsk`. The dump first walks the protocol rhashtable for bound sockets, then walks the multicast-only list for sockets not in the hash. Progress is stored in `cb->args` so multipart dumps can resume after skb exhaustion.

## Dependencies
This file depends on sock_diag, netlink_diag UAPI structures, rhashtable iterators, the global `nl_table`, `nl_table_lock`, and private `struct netlink_sock` details from `af_netlink.h`.

## Integration points
It exposes AF_NETLINK state through the generic socket diagnostics channel. It must track the same socket lifetime and table rules as `af_netlink.c`, including hashed sockets and multicast listener lists.

## Risks
The rhashtable iterator in `cb->args[2]` must be exited and freed on all dump completion paths. The dump interleaves lockless hash walking with locked multicast-list walking, so progress counters must not skip or duplicate entries unexpectedly. Optional attributes can fail with `-EMSGSIZE` and require trimming the netlink message.

## Test/build signals
Build requires netlink diagnostic headers and sock_diag module support. Runtime signals include `ss`/sock_diag dumps for all protocols and a single protocol, correct `NDIAG_SHOW_GROUPS`, `NDIAG_SHOW_MEMINFO`, and `NDIAG_SHOW_FLAGS` output, successful multipart continuation, and clean module unload.
