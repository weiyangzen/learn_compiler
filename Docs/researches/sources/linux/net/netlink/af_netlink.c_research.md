# Research: sources/linux/net/netlink/af_netlink.c

## Purpose
`af_netlink.c` implements the PF_NETLINK socket family: user/kernel message transport, multicast group management, dump callbacks, acknowledgements, `/proc/net/netlink` iteration, notifier hooks, and kernel netlink socket registration.

## Important APIs/data structures
- `struct netlink_sock` instances are allocated as `struct sock` private storage and hold port IDs, multicast subscriptions, destination addressing, dump callback state, feature flags, wait queues, and protocol-specific callbacks.
- `struct netlink_table *nl_table` indexes each netlink protocol by `MAX_LINKS`, with an rhashtable for bound sockets, multicast listener bitmap, callback hooks, and module ownership.
- `netlink_create()`, `netlink_bind()`, `netlink_connect()`, `netlink_sendmsg()`, and `netlink_recvmsg()` provide the socket operations exposed by `netlink_ops`.
- `__netlink_kernel_create()`, `netlink_kernel_release()`, `netlink_change_ngroups()`, `netlink_unicast()`, `netlink_broadcast_filtered()`, `netlink_ack()`, `netlink_rcv_skb()`, `__netlink_dump_start()`, and `nlmsg_notify()` are core exported helpers used by protocol families.
- `struct listeners`, `struct netlink_broadcast_data`, `struct nl_seq_iter`, and `struct netlink_callback` state drive multicast delivery, proc/BPF iteration, and multipart dumps.

## Control flow
Initialization registers the `NETLINK` proto, allocates `nl_table`, initializes each rhashtable, installs the usersock entry, registers PF_NETLINK, registers per-net proc/tap operations, and initializes rtnetlink. Socket creation validates type and protocol, resolves protocol module ownership from `nl_table`, allocates a `netlink_sock`, and attaches protocol callbacks.

Bind/autobind assigns a unique port ID through the rhashtable and applies multicast subscriptions after capability and protocol bind checks. Send paths copy credentials and destination metadata, autobind if necessary, then either unicast to a bound socket/kernel receiver or broadcast to listeners while honoring filters, excluded port IDs, congestion, and broadcast error flags. Receive paths expose packet info/control messages and trigger queued dump continuation when a dump is active.

Dump flow starts in `__netlink_dump_start()`, installs a `netlink_callback` on the destination socket, pins the callback module, optionally runs `start`, and calls `netlink_dump()`. Each dump iteration allocates an skb sized from `min_dump_alloc` and recent receive buffer length, invokes the dump callback, queues multipart data, and emits `NLMSG_DONE` plus optional extack TLVs before dropping module and skb references.

## Dependencies
This file depends on core socket, skb, net namespace, rhashtable, procfs, BPF iterator, notifier, capability, security, scm credentials, and rtnetlink infrastructure. It includes `af_netlink.h` for private socket/table state and `genetlink.h` for generic-netlink socket-destruction synchronization.

## Integration points
All kernel netlink families register their kernel sockets through this file. Generic netlink uses the NETLINK_GENERIC table entry and release callback synchronization. Sock diagnostics reads `nl_table` and `netlink_sock` internals. Policy dump support is used when extended acknowledgements include policy data. User-visible integration points include PF_NETLINK sockets, multicast groups, `/proc/net/netlink`, BPF netlink iterators, and module autoload aliases.

## Risks
Correctness relies on RCU/rhashtable lifetime rules, `nl_table_lock`, and memory barriers around bound state and destination fields. Multicast group changes must preserve listener bitmaps and per-socket subscription counts. Dump callbacks are sensitive to module references, mutex state, receive memory accounting, and `-EMSGSIZE` semantics. Error paths must free skb, listener, group, and socket references without double-freeing. Capability checks gate non-root send/receive and namespace-sensitive operations.

## Test/build signals
Build coverage should include PF_NETLINK, CONFIG_PROC_FS, CONFIG_BPF_SYSCALL, and CONFIG_COMPAT_NETLINK_MESSAGES combinations. Runtime signals include socket create/bind/connect success and errors, autobind uniqueness, unicast to user and kernel sockets, multicast delivery and `-ESRCH` behavior, ENOBUFS/congestion reporting, ACK/extack TLV generation, multipart dumps ending with `NLMSG_DONE`, `/proc/net/netlink` output, and clean kernel socket release.
