# Research: sources/linux/net/mptcp/protocol.c

## Purpose

`protocol.c` is the core MPTCP socket implementation. It registers IPv4/IPv6 MPTCP protocols and socket ops, owns MPTCP send/receive queues, maps data sequence space onto TCP subflows, handles fallback, DATA_FIN and fast close state transitions, schedules retransmission and deferred work, accepts and joins subflows, and bridges MPTCP socket APIs to TCP subflow behavior.

## Important APIs and Data Structures

- `struct mptcp_sock` state is initialized in `__mptcp_init_sock()` and used throughout for sequence numbers, queues, path-manager data, scheduler pointer, timers, fallback flags, and subflow lists.
- `struct mptcp_data_frag` represents MPTCP-level send data backed by page frags and queued on `msk->rtx_queue`.
- `MPTCP_SKB_CB()` carries MPTCP receive mapping metadata inside skb control buffers.
- Public/protocol callbacks include `mptcp_sendmsg()`, `mptcp_recvmsg()`, `mptcp_connect()`, `mptcp_close()`, `mptcp_shutdown()`, `mptcp_ioctl()`, `mptcp_stream_accept()`, `mptcp_poll()`, `mptcp_read_sock()`, and `mptcp_splice_read()`.
- Subflow selection helpers `mptcp_subflow_get_send()` and `mptcp_subflow_get_retrans()` are used by scheduler wrappers in `sched.c`.
- Lifecycle helpers include `__mptcp_try_fallback()`, `mptcp_finish_connect()`, `mptcp_finish_join()`, `mptcp_close_ssk()`, `__mptcp_close()`, `mptcp_destroy_common()`, and `mptcp_worker()`.

## Control Flow

Socket creation initializes MPTCP state, PM data, timers, scheduler, congestion-control name, and socket buffers. The first TCP subflow is lazily allocated by `__mptcp_nmpc_sk()` for bind/listen/connect or first-subflow-only sockopts.

Connect creates or reuses the first subflow, enters `TCP_SYN_SENT`, optionally falls back for MD5 or disabled active MPTCP, creates a token for MP_CAPABLE, initializes MPTCP write sequences from the subflow IDSN, and calls the TCP connect path. `mptcp_finish_connect()` later records keys, receive-space timing, and notifies PM of the new connection.

Sendmsg copies user data into MPTCP data fragments, advances `write_seq`, charges MPTCP socket memory, and queues fragments on `rtx_queue`. `__mptcp_push_pending()` asks the scheduler to mark subflows, locks each chosen subflow, calls `mptcp_sendmsg_frag()` to build TCP skbs with MPTCP extensions, updates `snd_nxt`/bytes sent, pushes TCP frames, and starts retransmission timing.

Receive flow starts in `mptcp_data_ready()` from a subflow. Mapped TCP skbs are converted to MPTCP sequence metadata, moved to the MPTCP receive queue when in order, or to an RB-tree out-of-order queue. Reader paths consume the MPTCP receive queue, update `bytes_consumed`, grow receive buffers based on subflow RTT samples, clean subflow receive buffers, and emit timestamp or TCP_INQ control messages when requested.

Retransmission uses `mptcp_retransmit_timer()` to schedule work, `__mptcp_retransmit_pending_data()` to re-inject unacked MPTCP fragments after subflow close/failover, and `__mptcp_retrans()` to select an idle subflow and resend outstanding data.

Close and shutdown implement MPTCP DATA_FIN semantics. `mptcp_close_state()` computes state transitions, `__mptcp_wr_shutdown()` reserves a DATA_FIN sequence byte, `mptcp_check_send_data_fin()` sends shutdown on subflows once pending data is pushed, and `mptcp_check_data_fin()`/`mptcp_check_data_fin_ack()` handle peer DATA_FIN and acknowledgments. Fast close resets subflows and destroys tokens.

Deferred work is split between `mptcp_worker()`, release callbacks, per-CPU delegated NAPI work, timers, and socket callback flags to avoid lock inversion between MPTCP socket locks and subflow locks.

## Dependencies

The file includes Linux networking headers, TCP internals, optional IPv6 transport headers, tracing, `protocol.h`, and `mib.h`. It calls into subflow, token, PM, scheduler, sockopt, crypto/checksum, memory-cgroup, RPS, and TCP stack helpers declared in the allowed header or kernel networking headers.

It depends on `sched.c` for scheduler registration and scheduling callbacks, `sockopt.c` for `mptcp_sockopt_sync_locked()` and `mptcp_set_rcvlowat()`, and PM files for connection/subflow events and policy decisions.

## Integration Points

- Linux protocol registration: `mptcp_prot`, `mptcp_stream_ops`, `mptcp_protosw`, and optional IPv6 variants register MPTCP as `IPPROTO_MPTCP`.
- TCP subflows: MPTCP uses TCP sockets for actual transport, writes MPTCP DSS metadata into skb extensions, and grafts subflows to the MPTCP parent socket.
- Path manager: new connections, fully established state, subflow joins, subflow closure, PM worker work, and PM event emission all cross into PM code.
- Scheduler: core code supplies default subflow-picking helpers while `sched.c` invokes them or custom scheduler ops.
- Userspace ABI: send/recv/poll/ioctl/listen/accept/splice behavior is surfaced through standard socket operations.

## Risks

- Lock ordering is complex: MPTCP socket locks, data locks, subflow locks, BH contexts, release callbacks, and delegated NAPI work must stay ordered to avoid deadlocks.
- Receive memory accounting is split between subflows, MPTCP socket receive queue, backlog, and memcg adoption during accept. Regressions can produce leaks, negative accounting, or drops.
- Fallback paths require no out-of-order MPTCP data and coordinate `allow_subflows`/`allow_infinite_fallback`; invalid fallback timing can corrupt sequence mapping.
- DATA_FIN and fast-close paths manipulate socket state, shutdown bits, timers, and subflow shutdowns. These are sensitive to races with worker/timer callbacks.
- Scheduler decisions depend on subflow pacing, stale state, backup flags, and memory availability. Incorrect scheduled-bit handling can stall transmission or choose unusable subflows.

## Test and Build Signals

- Build signals include successful compilation of `mptcp_prot`, IPv6 optional registration, tracepoints, skb extension size `BUILD_BUG_ON()` checks, and all cross-file declarations from `protocol.h`.
- Runtime signals should include MPTCP selftests for connect/listen/accept, fallback to TCP, MP_JOIN, address manager events, send/recv data integrity, out-of-order receive, retransmission after subflow failure, fast close, DATA_FIN state transitions, poll/ioctl behavior, splice/read_sock paths, and IPv6.
- Stress tests should target concurrent close while receiving, subflow join during accept, memory pressure, and retransmission timer behavior.
