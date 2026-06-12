# Research: sources/linux/drivers/infiniband/sw/siw/siw_cm.c

## Purpose
`siw_cm.c` implements SIW connection management over kernel TCP sockets and the iWARP MPA connection handshake. It creates active and passive TCP connections, manages connection endpoints, installs/restores socket callbacks, negotiates MPA v1/v2 options such as CRC and IRD/ORD, transitions QPs into RDMA mode, and reports IWCM connection events.

## Important APIs/Data Structures
- Public IWCM entry points: `siw_connect()`, `siw_accept()`, `siw_reject()`, `siw_create_listen()`, `siw_destroy_listen()`, `siw_cm_init()`, and `siw_cm_exit()`.
- `struct siw_cep` instances are allocated by `siw_cep_alloc()` and carry the IWCM ID, socket, optional QP, listener linkage, MPA parser state, negotiated ORD/IRD, saved socket callbacks, and a small freelist of `struct siw_cm_work`.
- `siw_cm_queue_work()` schedules serialized connection work on `siw_cm_wq`; work types cover accepting TCP connections, reading MPA headers, closing LLP state, peer close, and MPA timeouts.
- MPA helpers `siw_send_mpareqrep()`, `siw_recv_mpa_rr()`, `siw_proc_mpareq()`, and `siw_proc_mpareply()` handle request/reply formatting, private data, enhanced v2 control fields, GSO, CRC, marker rejection, and peer-to-peer RTR mode.
- Socket callback adapters include `siw_cm_llp_state_change()`, `siw_cm_llp_data_ready()`, `siw_cm_llp_write_space()`, `siw_cm_llp_error_report()`, and the special `siw_rtr_data_ready()` first-frame handler.

## Control Flow
Active connect validates addresses and QP parameters, creates and binds/connects a TCP socket, allocates a CEP, associates the CEP with the socket and QP, sends an MPA request, and arms an MPA reply timeout. Data-ready work reads the MPA reply; success negotiates CRC/IRD/ORD, moves the QP to RTS through `siw_qp_modify()`, installs QP socket callbacks, optionally sends a peer-to-peer zero-length RDMA frame, and upcalls `IW_CM_EVENT_CONNECT_REPLY`.

Passive listen creates a bound/listening socket, allocates a listening CEP, and stores it in `id->provider_data`. TCP established callbacks enqueue accept work, which accepts a child socket, creates a child CEP, waits for or immediately processes the MPA request, and reports `IW_CM_EVENT_CONNECT_REQUEST`. `siw_accept()` attaches the chosen QP, negotiates limits, moves the QP to RTS, sends the MPA reply, and either waits for peer RTR data or reports `IW_CM_EVENT_ESTABLISHED`. Reject sends an MPA reject reply when protocol revision supports it and closes the CEP.

Close and error paths funnel through CM work or `siw_qp_cm_drop()`: they suspend RX/TX, send TERMINATE if appropriate, raise IWCM close/disconnect/connect-failure events, restore socket callbacks, release sockets, drop QP/CEP references, cancel MPA timers, and mark endpoints closed.

## Dependencies
The file depends on Linux socket/TCP APIs, workqueues, notifier-safe socket callbacks, `rdma/iw_cm.h`, RDMA verbs types, MPA/iWARP protocol constants from `iwarp.h` via `siw.h`, and QP helpers from `siw_verbs.h`. It also uses module-wide SIW policy constants from `siw_main.c` such as `mpa_version`, `mpa_crc_required`, `mpa_crc_strict`, `try_gso`, `siw_tcp_nagle`, and `peer_to_peer`.

## Integration Points
`siw_main.c` registers these IWCM callbacks in `ib_device_ops` and initializes the CM workqueue during module load. `siw_qp.c` calls `siw_qp_cm_drop()` and exposes socket callbacks once a connection is in RDMA mode. `siw_qp_rx.c` is invoked through `tcp_read_sock()` after QP ownership of the socket is installed. RDMA core and IWCM receive asynchronous events through `id->event_handler()`.

## Risks
CEP lifetime is delicate because sockets, QPs, listeners, timers, work items, and IWCM IDs all hold references. Socket callbacks must be restored exactly once and under `sk_callback_lock`. MPA private data parsing rejects extra bytes and unsupported markers, so partial reads and peer protocol violations must not leak `pdata` or CEP references. The single-threaded workqueue preserves ordering but means blocked or long work can delay all SIW CM events. Active and passive error paths contain many partial-init branches where socket and CEP cleanup order is critical.

## Test/Build Signals
Build signals include successful compilation against current socket callback prototypes and IWCM event structures. Runtime signals include active/passive RC connection establishment, MPA v1/v2 negotiation, CRC-required/strict combinations, timeout handling for missing MPA request/reply, listener teardown, IPv4/IPv6 bind/connect, wildcard listener device binding, peer close during handshake and RDMA mode, and clean QP/CEP reference release after connect failure.
