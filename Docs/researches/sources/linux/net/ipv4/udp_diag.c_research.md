# Research: sources/linux/net/ipv4/udp_diag.c

## Purpose
This module exposes UDP sockets through the SOCK_DIAG/INET_DIAG netlink interface. It supports table dumps, single-socket lookup, queue/memory reporting, and optional socket destruction through diagnostic requests.

## Important APIs/data structures
- `udp_diag_handler` is the registered `struct inet_diag_handler` for `IPPROTO_UDP`.
- `udp_diag_dump()` iterates the UDP hash table in the request network namespace.
- `udp_diag_dump_one()` looks up a single IPv4 or IPv6 UDP socket and sends one netlink reply.
- `udp_diag_get_info()` fills receive and write queue sizes from `udp_rqueue_get()` and `sk_wmem_alloc_get()`.
- `udp_diag_destroy()` is compiled under `CONFIG_INET_DIAG_DESTROY` and aborts matched sockets through `sock_diag_destroy()`.

## Control flow
Module initialization calls `inet_diag_register(&udp_diag_handler)`. Dump requests use callback cursor state in `cb->args[0]` and `cb->args[1]` to resume by hash slot and socket index. Each candidate socket is filtered by net namespace, requested state mask, address family, source port, destination port, and bytecode predicate (`inet_diag_bc_sk`). Matching sockets are formatted by `inet_sk_diag_fill()`.

Single-object requests run under RCU, perform family-specific UDP lookup, acquire a socket ref if possible, check the diag cookie, allocate a netlink skb sized for the diag message and memory info, fill it, and unicast it to the requester. Destroy requests mirror lookup logic, including IPv4-mapped IPv6 handling, validate the cookie, and request an abort with `ECONNABORTED`.

## Dependencies
The module depends on `linux/inet_diag.h`, `linux/sock_diag.h`, `linux/udp.h`, and `net/udp.h`. IPv6 lookup support is conditional on `CONFIG_IPV6`; destroy support is conditional on `CONFIG_INET_DIAG_DESTROY`.

## Integration points
It integrates directly with the UDP hash table from `net->ipv4.udp_table`, with IPv4 lookup through `__udp4_lib_lookup`, and with IPv6 lookup through `__udp6_lib_lookup` when available. Userspace tools such as `ss` consume this netlink interface. The module advertises a netlink alias for SOCK_DIAG UDP.

## Risks
The dump path holds bucket spinlocks while filling messages, so output routines must not sleep unexpectedly. Cursor state must remain consistent when sockets are inserted or removed during a dump. Single lookups rely on refcount acquisition after RCU lookup; failure to acquire is treated as no socket. Destroy requests must validate cookies to avoid aborting reused sockets.

## Test/build signals
Build signals are the `module_init`, `module_exit`, GPL license, and SOCK_DIAG alias. Runtime validation comes from `ss -u`, filtered inet_diag requests, IPv4/IPv6 single-socket queries, queue-size visibility, and optional diag destroy tests when `CONFIG_INET_DIAG_DESTROY` is enabled.
