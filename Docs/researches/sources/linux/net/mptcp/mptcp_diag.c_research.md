# Research: sources/linux/net/mptcp/mptcp_diag.c

## Purpose

`mptcp_diag.c` implements SOCK_DIAG support for MPTCP sockets. It dumps individual and enumerated MPTCP sockets, includes MPTCP-specific info, and exposes listener queue sizing through inet_diag.

## Important APIs/Data Structures

- `mptcp_diag_handler` registers an inet_diag handler for `IPPROTO_MPTCP`.
- `mptcp_diag_dump_one()` returns a single MPTCP socket selected by token/cookie.
- `mptcp_diag_dump()` iterates established MPTCP sockets by token table and listeners by TCP listen hash.
- `struct mptcp_diag_ctx` stores dump cursor positions for token-table and listener iteration.
- `mptcp_diag_get_info()` fills queue sizes and optional `struct mptcp_info`.

## Control Flow

Single-socket lookup uses `mptcp_token_get_sock()` with the request cookie, allocates a reply skb, fills inet_diag fields, and unicasts the result. Dump mode iterates token-table sockets with `mptcp_token_iter_next()`, filters by state, family, source port, destination port, and bytecode condition, then emits inet_diag entries. If listening sockets are requested, it scans TCP listen hash buckets, finds listeners using the MPTCP ULP, switches to their MPTCP parent connection, applies filters, takes references, and emits them. Cursor fields in `cb->ctx` allow continuation after a full skb.

`mptcp_diag_get_info()` reports receive queue as socket receive memory plus MPTCP backlog length, write queue as socket write memory, and for listeners overrides queue fields with the first TCP listener's accept backlog/max backlog. It optionally fills `struct mptcp_info`.

## Dependencies

The file depends on inet_diag, netlink callbacks, TCP listen hash internals, MPTCP token iteration, MPTCP socket/subflow helpers, socket reference counting, and CAP_NET_ADMIN checks performed by netlink helper functions.

## Integration Points

The module is built under `CONFIG_INET_MPTCP_DIAG` and registers with inet_diag at module init. User space tools such as `ss` or custom SOCK_DIAG clients use it to inspect MPTCP sockets. It complements `diag.c`, which emits per-subflow ULP details.

## Risks

Dump iteration spans RCU, spinlocks, and socket references; missing reference checks could race socket teardown. Listener dumping must avoid returning TCP subflow sockets instead of the owning MPTCP socket. Cursor handling must retry the right socket after skb exhaustion. `dump_one()` treats the cookie as an MPTCP token, so callers must provide the expected identifier.

## Test/Build Signals

Build with `CONFIG_INET_MPTCP_DIAG`. Runtime signals include successful `ss`/inet_diag dumps of MPTCP established and listening sockets, correct family/port/state filtering, correct queue values on listeners, successful single-socket lookup by token, and clean module register/unregister.
