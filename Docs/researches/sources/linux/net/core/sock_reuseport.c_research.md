# Research: sources/linux/net/core/sock_reuseport.c

## Purpose

`sock_reuseport.c` manages SO_REUSEPORT socket groups. It maintains group membership arrays, grows and frees reuseport groups, selects receiving sockets by hash or BPF policy, supports TCP listener/request migration, tracks incoming CPU hints, and attaches or detaches reuseport BPF programs.

## Important APIs/Data Structures

Important exported APIs include `reuseport_alloc`, `reuseport_add_sock`, `reuseport_detach_sock`, `reuseport_stop_listen_sock`, `reuseport_select_sock`, `reuseport_migrate_sock`, `reuseport_attach_prog`, `reuseport_detach_prog`, `reuseport_has_conns_set`, and `reuseport_update_incoming_cpu`.

The central structure is `struct sock_reuseport`, reached through `sk->sk_reuseport_cb` under RCU. It contains socket arrays, counts for active and closed sockets, a reuseport id, flags such as `bind_inany` and `has_conns`, an optional BPF program pointer, incoming CPU accounting, and TCP migration state. Global mutation is serialized by `reuseport_lock`; ids come from `reuseport_ida`.

## Control Flow

Group creation starts with `reuseport_alloc`, which allocates an initial group, assigns an id, inserts the first socket, and publishes it with RCU. `reuseport_add_sock` ensures the peer socket has a group, handles resurrection of previously shutdown sockets, grows the group if full, inserts the new socket, and retires any replaced one-socket group after RCU.

Listening sockets that stop listening call `reuseport_stop_listen_sock`. TCP sockets capable of request migration are moved from the active section to the closed section; others are detached immediately. `reuseport_detach_sock` clears the socket callback pointer, notifies BPF sockarray reuseport state, removes the socket from either active or closed storage, and frees an empty group after RCU.

Packet selection goes through `reuseport_select_sock`: under RCU it reads the group, loads the BPF program and socket count, runs either SK_REUSEPORT BPF or classic BPF when available, and falls back to `reuseport_select_sock_by_hash`. Migration uses `reuseport_migrate_sock`, which can run a migrate-capable BPF program or fall back to hash selection, then takes a socket reference for the selected listener.

## Dependencies

The file depends on socket, IP, BPF, RCU, IDA, skb, and reuseport helper APIs. It integrates with per-net TCP migration sysctl state via `sock_net(sk)->ipv4.sysctl_tcp_migrate_req`, with BPF program types and attach types, and with socket states such as `TCP_ESTABLISHED`.

## Integration Points

Generic socket options in `sock.c` call into this file for `SO_REUSEPORT`, `SO_INCOMING_CPU`, attach/detach reuseport filters, and socket destruction. Receive paths use `reuseport_select_sock` to distribute packets across listeners. TCP accept/request handling uses `reuseport_migrate_sock` when a listener closes or shuts down but its children can migrate. BPF integration supports both classic reuseport filters and `BPF_PROG_TYPE_SK_REUSEPORT` programs.

## Risks

Concurrency is the main risk. Membership updates use a global spinlock while readers use RCU and memory barriers (`smp_wmb`/`smp_rmb`) to see initialized sockets and counts. Growth temporarily shares BPF program pointers between old and new groups, so freeing must not double-release programs. Closed-socket handling and resurrection are subtle because a socket can move between active groups or from the closed section back to listening. Selection must avoid established sockets and preserve CPU-affinity heuristics without starving valid sockets.

## Test/Build Signals

Runtime signals include correct SO_REUSEPORT grouping, fallback hash distribution, BPF-selected indices, `-EINVAL`/`-ENOENT` behavior for bad BPF attach/detach cases, and TCP migration failure accounting through `LINUX_MIB_TCPMIGRATEREQFAILURE`. Build signals include successful compilation with BPF and TCP migration paths enabled and correct RCU freeing of empty groups and attached programs.
