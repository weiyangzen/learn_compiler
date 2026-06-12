# Research: sources/linux/net/core/sock_diag.c

## Purpose

`sock_diag.c` implements the generic NETLINK_SOCK_DIAG front end. It provides handler registration by address family, cookie helpers for stable socket identification, netlink request dispatch for diagnostics and destroy requests, optional INET compatibility dispatch, and asynchronous destroy-event broadcasting to subscribed netlink groups.

## Important APIs/Data Structures

Important APIs include `sock_diag_check_cookie`, `sock_diag_save_cookie`, `sock_diag_put_meminfo`, `sock_diag_put_filterinfo`, `sock_diag_register`, `sock_diag_unregister`, `sock_diag_register_inet_compat`, `sock_diag_unregister_inet_compat`, `sock_diag_broadcast_destroy`, and `sock_diag_destroy`.

The main data structures are the RCU-protected `sock_diag_handlers[AF_MAX]` table, the RCU-protected `inet_rcv_compat` pointer, `struct sock_diag_handler`, `struct sock_diag_inet_compat`, `struct broadcast_sk`, and per-net `net->diag_nlsk`. `DEFINE_COOKIE(sock_cookie)` backs per-socket cookie generation through `__sock_gen_cookie`.

## Control Flow

Netlink receive starts at `sock_diag_rcv`, which passes skb messages to `netlink_rcv_skb` and `sock_diag_rcv_msg`. Legacy `TCPDIAG_GETSOCK` requests use the optional INET compatibility handler, loading a module on demand if no handler is registered. `SOCK_DIAG_BY_FAMILY` and `SOCK_DESTROY` go through `__sock_diag_cmd`, which validates the family, applies `array_index_nospec`, optionally requests a diagnostic module, pins the registered handler module, and calls either `dump` or `destroy`.

Destroy notifications use `sock_diag_broadcast_destroy`. Because callers may be in interrupt context, it allocates a small work item with `GFP_ATOMIC`, queues it on `broadcast_wq`, and lets `sock_diag_broadcast_destroy_work` build a diagnostic netlink message and multicast it before finally destructing the socket. If allocation fails, it falls back to direct `sk_destruct`.

## Dependencies

The file depends on netlink, socket, skb, module, cookie, BPF filter, TCP/INET diag, and namespace support. It relies on `sock.c` for `sk_get_meminfo`, `sock_load_diag_module`, `sk_destruct`, `sock_gen_cookie`, and protocol `diag_destroy` callbacks. It relies on registered family-specific diagnostic modules to implement actual dumps and destruction semantics.

## Integration Points

Per-network-namespace initialization creates `net->diag_nlsk` with `NETLINK_SOCK_DIAG`, destroy groups, non-root receive permission, and bind-time module loading for INET/INET6 destroy groups. Protocol and family modules integrate by registering `struct sock_diag_handler` entries. Generic sockets integrate through destroy listeners: `sock.c` can defer final destruction to `sock_diag_broadcast_destroy` when listeners are present.

## Risks

Handler lookup and use require correct RCU and module reference pairing; missing `try_module_get` or `module_put` discipline could race module unload. Cookie checks must remain stable under concurrent generation. Destroy broadcasting is sensitive to allocation context, workqueue lifetime, and ensuring `sk_destruct` runs exactly once. `sock_diag_put_filterinfo` exposes classic BPF filter bytecode only when policy permits, so authorization and zero-length attribute behavior matter.

## Test/Build Signals

Build signals include the `device_initcall(sock_diag_init)` path and successful pernet registration. Runtime signals include creation of the NETLINK_SOCK_DIAG socket per namespace, successful handler registration conflicts returning `-EBUSY`, cookie mismatch returning `-ESTALE`, destroy calls requiring `CAP_NET_ADMIN`, and multicast destroy events on groups such as TCP/UDP INET and INET6 destroy groups.
