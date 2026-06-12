# Research: sources/linux/net/ipv4/tcp_diag.c

## Purpose
`tcp_diag.c` implements the TCP inet_diag handler for netlink socket diagnostics. It dumps and queries TCP sockets across listen, bound-inactive, established/hash, time-wait, and request-sock states, adds TCP-specific auxiliary data, and optionally destroys matching sockets.

## Important APIs/data structures
- `tcp_diag_handler` is the `struct inet_diag_handler` registered for `IPPROTO_TCP`.
- `tcp_diag_get_info()` fills queue lengths and optional `struct tcp_info`.
- `tcp_diag_get_aux()` and `tcp_diag_get_aux_size()` add optional MD5 signature data, ULP info, TCP info sizing, meminfo sizing, congestion-control info sizing, and padding.
- `tcp_twsk_diag_fill()`, `tcp_req_diag_fill()`, and `sk_diag_fill()` format time-wait, SYN-recv request, and full sockets.
- `tcp_diag_dump()` walks listen hash, bind hash, and established hash tables while tracking netlink callback cursor state.
- `tcp_diag_dump_one()` finds one socket by inet_diag ID and unicasts a reply.
- Under `CONFIG_INET_DIAG_DESTROY`, `tcp_diag_destroy()` aborts a matching socket.

## Control flow
Module initialization registers the TCP handler with inet_diag. Dump requests enter `tcp_diag_dump()`, which first handles listeners if requested, then bound inactive sockets, then regular established hash entries. It filters by net namespace, state mask, family, ports, bytecode predicate, and cookies. To limit time spent with bottom halves disabled, hash walks collect at most `SKARR_SZ` socket references under a lock, release the lock, fill netlink records, drop references, and resume via `cb->args`. Single-socket queries call `tcp_diag_find_one_icsk()`, allocate a response sized by `tcp_diag_get_aux_size()`, fill it, and unicast it.

## Dependencies
The file depends on inet_diag, sock_diag, netlink, IPv4 and optional IPv6 inet hash lookups, TCP internals, optional `CONFIG_TCP_MD5SIG`, optional ULP callbacks, and optional `CONFIG_INET_DIAG_DESTROY`.

## Integration points
Userspace tools such as `ss` and `iproute2` interact with this handler through `NETLINK_SOCK_DIAG`. TCP ULPs integrate by providing `get_info` and `get_info_size` callbacks. TCP MD5 state is exposed only to `CAP_NET_ADMIN`. The handler is tied to TCP hash tables through `net->ipv4.tcp_death_row.hashinfo`.

## Risks
The dump code is concurrency-sensitive: it walks lock-protected hash tables, stores cursors across netlink dump iterations, and must hold references before filling outside locks. Incorrect cursor updates can skip or duplicate sockets. Size estimates in `tcp_diag_get_aux_size()` must remain conservative enough to avoid `-EMSGSIZE`. Time-wait layout assumptions are guarded by `BUILD_BUG_ON` checks because diagnostics treat time-wait sockets through common socket fields.

## Test/build signals
Build coverage should include IPv4-only, IPv6-enabled, MD5 signature, ULP, and inet_diag destroy configurations. Runtime tests should run `ss -tin`, state-filtered dumps, single-socket queries, listener and SYN_RECV visibility, CAP_NET_ADMIN-gated MD5/mark fields, ULP info export, and optional destroy requests. Stress tests should exercise large socket tables to validate cursor and reference handling.
