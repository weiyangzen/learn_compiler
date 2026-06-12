# Research: sources/linux/net/smc/af_smc.c

## Purpose

`af_smc.c` is the AF_SMC socket-family implementation. It exposes Linux socket operations for SMC sockets while using an internal TCP "CLC" socket for initial reachability, negotiation, fallback, and some delegated socket options. The file owns socket lifecycle setup, connect/listen/accept handshakes, TCP fallback switching, SMC-R/SMC-D connection establishment, socket option plumbing, polling, shutdown, splice, and netlink toggles for handshake limiting.

## Important APIs/data structures

- Public socket operations declared in `smc.h`: `smc_release()`, `smc_bind()`, `smc_connect()`, `smc_accept()`, `smc_listen()`, `smc_sendmsg()`, `smc_recvmsg()`, `smc_poll()`, `smc_shutdown()`, `smc_setsockopt()`, `smc_getsockopt()`, `smc_ioctl()`, and `smc_splice_read()`.
- `struct smc_sock` is the central per-socket object. This file initializes its embedded `struct sock`, `struct smc_connection`, work items, accept queue, fallback fields, callback backups, and `clcsock_release_lock`.
- `struct smc_init_info` carries transient negotiation state for device discovery, protocol version, SMC-R/SMC-D mode, VLAN, GID/CHID, first-contact state, release/features, and link-group limits.
- Workqueues are central integration points: `smc_hs_wq` for CLC handshakes, `smc_tcp_ls_wq` for TCP accept processing, and `smc_close_wq` for close processing.
- Fallback state is represented by `smc->use_fallback` plus `fallback_rsn`; callback replacement forwards readiness/error notifications between the CLC TCP socket and the SMC socket.
- Connection state uses the `enum smc_state` values from `smc.h`, including `SMC_INIT`, `SMC_LISTEN`, `SMC_ACTIVE`, close-wait states, abort states, and `SMC_CLOSED`.

## Control flow

Creation and initialization start in `smc_create()`/`smc_sock_alloc()` and `smc_sk_init()`: the code allocates an SMC `struct sock`, initializes work items, hashes the socket, sets default SMC buffer sizes, initializes locks, assumes non-fallback SMC operation, and calls `smc_close_init()`. `smc_create_clcsk()` creates the internal TCP socket used for CLC negotiation and fallback.

Client connection begins at `smc_connect()`. The function validates state, connects the internal TCP socket, then either queues `smc_connect_work()` for nonblocking operation or calls `__smc_connect()` inline. `__smc_connect()` checks whether TCP SYN negotiated SMC capability, rejects IPsec, discovers VLAN and candidate SMC-R/SMC-D devices, sends a CLC proposal, waits for a CLC accept, validates accepted mode/version, and branches into `smc_connect_rdma()` or `smc_connect_ism()`. Those helpers create or join link groups, allocate buffers, initialize TX/RX, exchange confirm messages, and transition the socket to `SMC_ACTIVE`. On recoverable negotiation failure, `smc_connect_decline_fallback()` may send a decline and switch to TCP fallback.

Server listen begins at `smc_listen()`: it copies relevant settings to the CLC socket, marks TCP SYNs as SMC-capable if not already in fallback, replaces the CLC socket data-ready callback, hooks TCP `syn_recv_sock`, and calls `kernel_listen()`. `smc_tcp_listen_work()` accepts TCP children into new SMC sockets and queues `smc_listen_work()`. The listen worker receives a proposal, performs version/feature checks, initializes RX/TX, selects SMC-R or SMC-D resources, sends CLC accept, waits for confirm, finishes RDMA setup if needed, then enqueues the child for `smc_accept()`. Errors go through `smc_listen_decline()` and may fall back.

Data-path socket operations either delegate to the CLC socket when `use_fallback` is set or call SMC TX/RX helpers. `smc_sendmsg()` rejects unsupported fast open except when it can trigger early fallback. `smc_recvmsg()` and `smc_splice_read()` reject unconnected/listening/closed states and return EOF for close states that have no more readable data. `smc_poll()` reports readiness from SMC buffer counters and close state, or delegates to the CLC socket in fallback mode.

Shutdown and release cross into `smc_close.c`. `smc_shutdown()` maps `SHUT_WR` to `smc_close_shutdown_write()` and `SHUT_RDWR` to `smc_close_active()`. `smc_release()` cancels pending connect work, handles a dangling nonblocking connect, locks appropriately, calls `__smc_release()`, orphans the socket, and drops references.

## Dependencies

This file depends heavily on `smc_clc.c` for CLC messages, `smc_core` for link-group and connection creation/freeing, `smc_ib` and `smc_ism` for SMC-R/SMC-D resources, `smc_tx`/`smc_rx` for data movement, `smc_close` for close-state handling, `smc_llc` for SMC-R link confirmation, and TCP/INET helpers for the underlying CLC socket. Net namespace settings and counters come from `smc_netns`, `smc_sysctl`, and `smc_stats`.

## Integration points

- AF_SMC socket operations are registered through protocol/socket-family setup later in the file, binding this implementation to normal Linux socket calls.
- CLC negotiation is the bridge between AF_SMC sockets and TCP stream exchange.
- SMC-R integration uses RoCE devices, QPs, RMB registration, LLC confirmation, and link groups.
- SMC-D integration uses ISM devices, DMB/RMB attachment, CHID/GID selection, and optional no-copy DMB handling.
- Fallback integrates with the CLC TCP socket by moving file/private data and forwarding callbacks so existing users see TCP behavior through the original socket.
- Netlink handlers expose and mutate the handshake-limitation flag.

## Risks

- The file is concurrency-sensitive: socket lock release/reacquire around work cancellation, CLC release, and close transitions must preserve references exactly.
- Fallback callback replacement/restoration is fragile because it rewires TCP socket callbacks and file ownership.
- Client/server first-contact paths must serialize link-group creation with `smc_client_lgr_pending` and `smc_server_lgr_pending`; missing unlocks or wrong abort paths can leak link groups or buffers.
- Version/mode fallback behavior depends on precise CLC decline reasons and whether the reason is negative or peer-decline.
- Listen work can race parent socket closure; most exits route through helpers, but early returns in worker context require careful lock/reference assumptions.
- User-facing readiness relies on atomic buffer counters (`sndbuf_space`, `bytes_to_rcv`) and close flags; stale updates can produce missed wakeups or false readiness.

## Test/build signals

- Build coverage should include AF_SMC with and without IPv6, SMC-D/ISM, SMC-R/RDMA, CONFIG_XFRM, and s390 SEID-related paths where applicable.
- Functional signals include successful TCP fallback when peers lack SMC SYN capability, IPsec fallback, unsupported TCP fastopen fallback/error behavior, blocking and nonblocking connect, listen/accept with and without `TCP_DEFER_ACCEPT`, and clean `close()`/`shutdown()` transitions.
- Data-path tests should cover send/receive, poll readiness, urgent data reporting through `ioctl(SIOCATMARK)`/`EPOLLPRI`, splice read, and socket options delegated to the CLC socket.
- Stress tests should target concurrent accept/close, nonblocking connect cancellation, fallback while pollers are waiting, and link-group abort during active traffic.
