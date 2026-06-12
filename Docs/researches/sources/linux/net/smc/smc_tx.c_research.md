# Research: sources/linux/net/smc/smc_tx.c

## Purpose

`smc_tx.c` implements send-side SMC socket handling. It copies user data into the local send buffer, manages send-buffer backpressure and corking, transfers prepared data to the peer with SMC-R RDMA writes or SMC-D ISM writes, and sends CDC messages to advertise producer and consumer cursor changes.

## Important APIs and Data Structures

- `smc_tx_sendmsg()` is the socket-layer send entry point.
- `smc_tx_sndbuf_nonempty()` triggers transfer of prepared send-buffer data.
- `smc_tx_pending()` and `smc_tx_work()` retry sends from process/workqueue context.
- `smc_tx_consumer_update()` sends receive consumer cursor updates to the peer.
- `smcd_tx_ism_write()` performs SMC-D data movement, while `smcr_tx_rdma_writes()` prepares SMC-R RDMA write work requests.
- Cursors include `tx_curs_prep`, `tx_curs_sent`, `local_tx_ctrl.prod`, `local_tx_ctrl.cons`, and peer receive-space counters.

## Control Flow

`smc_tx_init()` installs `smc_tx_write_space()` as the socket write-space callback. `smc_tx_sendmsg()` checks socket errors and shutdown, records stats, waits for `sndbuf_space` when needed, copies up to available space into one or two wrapped send-buffer chunks, advances the prepared cursor, subtracts local send-buffer space, marks urgent data if needed, and either corks or calls `smc_tx_sndbuf_nonempty()`.

The consumer side first checks prepared bytes and peer RMBE space. SMC-R obtains a WR/CDC slot, holds the link, locks `send_lock`, prepares RDMA writes for the data chunks, and sends a CDC message. SMC-D writes data directly with `smc_ism_write()` unless the buffer is attached, then sends an SMC-D CDC message. Cursor advancement reduces peer RMBE space and advances producer/sent cursors.

`smc_tx_consumer_update()` compares confirmed and current receive consumer cursors and sends CDC updates when enough receive space has opened, when the peer requested an update, or when forced by urgent data handling.

## Dependencies

The file depends on SMC cursor arithmetic, CDC message allocation/sending, SMC WR layer, SMC close logic, SMC-D ISM operations, RDMA verbs through WR helpers, workqueues, socket wait queues, TCP corking state from the CLC socket, memory barriers, stats macros, and tracepoints.

## Integration Points

SMC socket send operations call `smc_tx_sendmsg()`. RX calls `smc_tx_consumer_update()` after consuming RMB data. CDC completion and peer cursor updates replenish `sndbuf_space` and `peer_rmbe_space`. Close paths use `smc_close_wake_tx_prepared()` after sends drain.

## Risks

The highest risk is cursor and space accounting across two rings: local send buffer and peer RMBE. `sndbuf_space`, `peer_rmbe_space`, prepared/sent cursors, urgent flags, and CDC pending counts must remain consistent under socket locking, softirq completions, and workqueue retries. Corking changes latency and batching behavior. Link changes during SMC-R transmission require rechecking `conn->lnk` while holding `send_lock`. Error paths must return queued byte counts when POSIX send semantics require partial success.

## Test and Build Signals

Build signals include SMC-R and SMC-D configurations with RDMA and ISM support. Runtime tests should cover blocking/nonblocking send, partial sends, `MSG_MORE`, TCP cork interaction, autocorking, urgent data, peer receive-window exhaustion, workqueue retry after WR slot pressure, link-down during send, and SMC-D attached-buffer behavior. Trace and stats should report TX lengths, corking, urgent data, and peer-full counters.
