# Research: sources/linux/net/tipc/socket.h

## Purpose

`socket.h` is the public internal header for the TIPC socket implementation. It exposes socket lifecycle, receive, binding, hash-table, netlink dump, diagnostic, and flow-control helpers to the rest of the TIPC subsystem.

## Important APIs/Data Structures

- Flow-control constants define compatibility message windows and receive-buffer sizing: `FLOWCTL_MSG_WIN`, `FLOWCTL_MSG_LIM`, `FLOWCTL_BLK_SZ`, `RCVBUF_MIN`, `RCVBUF_DEF`, and `RCVBUF_MAX`.
- `struct tipc_sock` is forward-declared so other files can refer to sockets without depending on the full private layout in `socket.c`.
- Initialization and teardown: `tipc_socket_init()` and `tipc_socket_stop()`.
- Receive entry points: `tipc_sk_rcv()` for normal delivery and `tipc_sk_mcast_rcv()` for multicast fanout.
- Per-net state: `tipc_sk_reinit()`, `tipc_sk_rht_init()`, and `tipc_sk_rht_destroy()`.
- Netlink/diagnostic helpers: `tipc_nl_sk_dump()`, `tipc_nl_publ_dump()`, `tipc_sk_fill_sock_diag()`, `tipc_nl_sk_walk()`, `tipc_dump_start()`, `__tipc_dump_start()`, and `tipc_dump_done()`.
- Utility helpers: `tipc_sock_get_portid()`, `tipc_sk_overlimit1()`, `tipc_sk_overlimit2()`, `tipc_sk_bind()`, and `tsk_set_importance()`.

## Control Flow

Callers include this header to enter the socket layer without seeing the private `struct tipc_sock` fields. TIPC module setup calls socket initialization; per-network-namespace setup initializes the socket hash table; packet ingress calls the receive entry points; topology and server code call binding and importance helpers; netlink dump handlers call the walk/start/done helpers.

## Dependencies

The header depends on `<net/sock.h>` for socket types and `<net/genetlink.h>` for netlink callback types. It also assumes TIPC constants such as `MAX_MSG_SIZE` are available through included networking headers in users of the header.

## Integration Points

- `topsrv.c` uses `tipc_sk_bind()`, `tsk_set_importance()`, and `tipc_sk_rcv()` for the topology service.
- Trace declarations use `tipc_sock_get_portid()` and receive-limit helpers.
- TIPC netlink and socket diagnostic code use the dump helpers to iterate sockets and serialize state.
- Core TIPC initialization uses the lifecycle and hash-table functions.

## Risks

- The flow-control constants are part of cross-file assumptions; changing them affects socket receive pressure and compatibility behavior.
- Because the full socket structure remains private, users must not infer layout from the forward declaration.
- Netlink walk callbacks receive live socket objects and must respect locking and reference expectations implemented in `socket.c`.

## Test/Build Signals

- Successful TIPC builds validate that all declarations match the definitions in `socket.c`.
- AF_TIPC socket creation, topology server startup, netlink socket dumps, and trace events are practical integration tests for the exported declarations.
