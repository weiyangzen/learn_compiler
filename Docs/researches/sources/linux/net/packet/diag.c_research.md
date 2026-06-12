# Research: sources/linux/net/packet/diag.c

## Purpose

`diag.c` implements SOCK_DIAG support for `AF_PACKET` sockets. It exports packet socket state to userspace over `NETLINK_SOCK_DIAG`, including bind information, flags, memberships, ring configuration, fanout, memory usage, and optional socket filters.

## Important APIs and Data Structures

The file uses `struct packet_sock` and ring/fanout types from `internal.h`. `packet_diag_handler` is the registered `sock_diag_handler` for `AF_PACKET`. `sk_diag_fill()` builds one `packet_diag_msg` plus requested attributes. Helper emitters include `pdiag_put_info()`, `pdiag_put_mclist()`, `pdiag_put_ring()`, `pdiag_put_rings_cfg()`, and `pdiag_put_fanout()`.

## Control Flow

`packet_diag_init()` registers the handler. Incoming dump requests enter `packet_diag_handler_dump()`, which validates request length, rejects protocol filtering for now, and only supports dump mode. `netlink_dump_start()` then repeatedly calls `packet_diag_dump()`. The dump walks `net->packet.sklist` under `sklist_lock`, resumes from `cb->args[0]`, and calls `sk_diag_fill()` for each socket in the requester's network namespace. `sk_diag_fill()` conditionally appends attributes based on `pdiag_show`, trimming the netlink message on any `-EMSGSIZE`.

## Dependencies

The file depends on `sock_diag`, netlink attributes, packet socket internals, per-net packet socket lists initialized by `af_packet.c`, user namespace UID munging, filter export helpers, and `fanout_mutex` exported from `af_packet.c`.

## Integration Points

Userspace tools such as `ss` or diagnostic consumers can request `SOCK_DIAG_BY_FAMILY` dumps for `AF_PACKET`. The report surface mirrors socket options maintained in `af_packet.c`, including TPACKET ring details and fanout IDs. Filter information is gated by `CAP_NET_ADMIN` in the netlink caller's context.

## Risks

Diagnostic output must not race with ring reconfiguration, fanout teardown, or multicast list changes. The file mitigates this with `pg_vec_lock`, `fanout_mutex`, `rtnl_lock()`, and `sklist_lock`, but stale or partially changing state remains the main risk. Attribute size failures must cancel messages correctly so userspace never sees malformed netlink payloads. Filter reporting must preserve capability checks because BPF programs can reveal privileged socket state.

## Test and Build Signals

Build signals include `CONFIG_PACKET_DIAG` with `CONFIG_PACKET` and netlink diagnostics. Runtime validation should create packet sockets with memberships, rings, fanout, filters, and memory pressure, then verify dump attributes match socket configuration. Tests should also cover unprivileged dumps, privileged filter visibility, partial netlink buffers causing dump continuation, and module unload after handler unregister.
