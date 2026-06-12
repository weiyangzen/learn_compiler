# Research: sources/linux/net/smc/smc_rx.c

## Purpose

`smc_rx.c` implements receive-side data handling for SMC sockets. It copies data from the receive memory buffer element into user iterators or splice pipes, maintains consumer cursors, handles urgent data semantics, wakes blocked readers, and advertises consumed receive space back to the peer with CDC cursor updates.

## Important APIs and Data Structures

- `smc_rx_recvmsg()` is the socket-layer receive entry point, called with the SMC socket lock held.
- `smc_rx_wait()` blocks until receive data, shutdown, error, abort, or caller-provided criteria become true.
- `smc_rx_update_consumer()` advances the local consumer cursor and calls `smc_tx_consumer_update()` to send cursor updates when needed.
- `struct smc_spd_priv`, `smc_pipe_ops`, and `smc_rx_splice()` manage pipe-backed zero-copy style receive exposure and delayed cursor advancement.
- Urgent data state is kept in `conn->urg_state`, `urg_curs`, `urg_rx_byte`, and `urg_rx_skip_pend`.

## Control Flow

`smc_rx_init()` installs `smc_rx_wake_up()` as `sk_data_ready`, clears splice state, and marks urgent data as already read. CDC receive handling elsewhere increments `bytes_to_rcv` and invokes the socket callback, which wakes poll, blocking readers, and async listeners.

`smc_rx_recvmsg()` rejects unsupported error-queue receive, listen sockets, and dispatches `MSG_OOB` to urgent receive handling. Normal receive computes the low-water target, checks shutdown and errors, waits through `smc_rx_wait()` if no data is available, then copies one or two ring-buffer chunks because the RMB can wrap. `MSG_PEEK` advances only a local peek cursor. Non-peek reads subtract from `bytes_to_rcv`, advance the consumer cursor, and may exit when urgent-inline handling reaches an urgent byte.

Splice receive builds a `splice_pipe_desc` pointing at pages from the RMB. It increments `splice_pending` and defers consumer cursor advancement until pipe buffer release, preventing the peer from reusing data still referenced by the pipe.

## Dependencies

This file depends on SMC cursor helpers, connection and buffer descriptors from SMC core, CDC send/update logic from `smc_tx.c` and `smc_cdc`, Linux socket wait queues, splice/pipe APIs, atomic counters, memory barriers, scatter-gather sync helpers, tracepoints, and SMC statistics macros.

## Integration Points

The socket protocol receive operation calls `smc_rx_recvmsg()`. CDC message receive paths invoke `sk_data_ready`, and TX-side cursor update code sends advertised receive-space changes. Splice integrates with VFS pipe buffers. Tracepoints and statistics expose receive lengths, urgent data, small buffers, and full RMB observations.

## Risks

Cursor accounting is fragile. `bytes_to_rcv`, `local_tx_ctrl.cons`, splice pending bytes, urgent byte skipping, and peeked bytes must stay consistent across wraparound and concurrent CDC updates. Splice is especially sensitive because the peer must not be told space is free until pipe pages are released. Memory barriers around atomic counter updates protect invariants used by send and receive paths. Urgent data behavior differs for inline and non-inline sockets and can easily regress POSIX-visible semantics.

## Test and Build Signals

Build signals include SMC with splice and tracing enabled. Runtime testing should cover blocking and nonblocking recv, `MSG_WAITALL`, `MSG_PEEK`, `MSG_TRUNC`, `MSG_OOB`, inline and non-inline urgent data, wrapped RMB copies, splice reads, peer shutdown, abort/error wakeups, and poll/epoll readiness. Useful failure signals include stuck readers, negative or oversized `bytes_to_rcv`, reused data during splice, and missing CDC consumer updates.
