# Research: sources/linux/net/smc/smc_close.c

## Purpose

`smc_close.c` implements normal and abnormal SMC socket close behavior. It sends CDC close flags, waits for pending prepared sends before close or shutdown-write, handles peer close/abort notifications from CDC receive work, cleans up listen accept queues, releases the internal CLC socket, and transitions the AF_SMC socket state machine through active, passive, and abort close states.

## Important APIs/data structures

- Public APIs: `smc_clcsock_release()`, `smc_close_wake_tx_prepared()`, `smc_close_abort()`, `smc_close_active_abort()`, `smc_close_active()`, `smc_close_shutdown_write()`, and `smc_close_init()`.
- Internal helpers: `smc_close_cleanup_listen()`, `smc_close_stream_wait()`, `smc_close_wr()`, `smc_close_final()`, `smc_close_cancel_work()`, `smc_close_sent_any_close()`, `smc_close_passive_abort_received()`, and `smc_close_passive_work()`.
- CDC close flags are carried in `conn->local_tx_ctrl.conn_state_flags`: `peer_done_writing`, `peer_conn_closed`, and `peer_conn_abort`.
- Peer close flags arrive in `conn->local_rx_ctrl.conn_state_flags` and are interpreted by `smc_cdc_rxed_any_close()` and `smc_cdc_rxed_any_close_or_senddone()`.
- Workqueue integration uses `conn->close_work`, initialized by `smc_close_init()` and queued by CDC receive logic.

## Control flow

`smc_clcsock_release()` cancels pending listen work when appropriate, takes `clcsock_release_lock`, clears `smc->clcsock`, and releases the TCP socket. Listen cleanup drains the pending accept queue and closes non-accepted children.

Before graceful close or shutdown-write, `smc_close_stream_wait()` checks for prepared but not yet transmitted sends, calls `smc_tx_pending()`, installs a wait entry, and waits until prepared sends drain, an abort/reset appears, the connection is killed, a signal arrives, or the timeout expires. `smc_close_wake_tx_prepared()` wakes this waiter via `sk_state_change()`.

Active full close in `smc_close_active()` switches on `sk_state`. `SMC_INIT` and `SMC_LISTEN` close locally; listen additionally shuts down the CLC listener, restores callbacks, drains pending accepts, and flushes TCP listen work. `SMC_ACTIVE` waits for prepared sends, cancels delayed TX work, sends final CDC close/abort depending on unread data, moves to `SMC_PEERCLOSEWAIT1`, and actively shuts down the CLC socket. Other close-wait states either send final close if only shutdown-write was sent, confirm peer close, move to peer-fin wait, or close after abort.

`smc_close_shutdown_write()` is a half-close path. From `SMC_ACTIVE` it waits for prepared sends, sends `peer_done_writing`, and moves to `SMC_PEERCLOSEWAIT1`. From `SMC_APPCLOSEWAIT1` it confirms the peer-side passive close with send-done and moves to `SMC_APPCLOSEWAIT2`.

Passive close is workqueue-driven. `smc_close_passive_work()` locks the socket, checks peer abort first, then transitions according to current state and received peer flags. It wakes readers and writers, signals state changes, frees the connection if the socket is closed and dead/detached, may release the CLC socket, and drops the socket reference taken by the work scheduler.

Abnormal local abort in `smc_close_active_abort()` sets socket errors, aborts the CLC TCP socket when applicable, cancels close/TX work, transitions to `SMC_CLOSED`, frees connection resources in states where no postponed passive close owns them, marks the socket dead, and releases the CLC socket when safe.

## Dependencies

Close handling depends on `smc_tx` for prepared-send detection and pending TX flushing, `smc_cdc` for sending close flags and reading peer close flags, `smc_core` through `smc_conn_free()`, AF_SMC accept helpers declared in `smc.h`, TCP abort/shutdown helpers, socket wait queues, and the close workqueue declared in `smc.h`.

## Integration points

- `af_smc.c` calls active close from `release()` and `shutdown()`, initializes close work during socket setup, and releases CLC sockets during final cleanup.
- `smc_cdc.c` queues `conn->close_work` when peer close, send-done, or abort flags arrive.
- TX code calls `smc_close_wake_tx_prepared()` when prepared data drains.
- Listen cleanup calls `smc_accept_dequeue()` and `smc_close_non_accepted()` from `af_smc.c`.
- CLC socket release interacts with fallback and listen callback restoration in `af_smc.c`.

## Risks

- Close state transitions are reference-count sensitive. Several paths call `sock_put()` for postponed passive closing; adding or moving transitions can create leaks or use-after-free.
- `smc_close_cancel_work()` releases and reacquires the socket lock around work cancellation. State can change while unlocked, so callers recheck state afterward.
- `smc_close_final()` sends abort rather than normal close if unread bytes remain. Miscounted `bytes_to_rcv` changes peer-visible close semantics.
- Blocking close waits are bounded by linger or `SMC_MAX_STREAM_WAIT_TIMEOUT`, but signal and killed-connection paths can exit early with data still pending.
- CLC socket release during close must not race fallback callback restoration or listen worker cancellation.
- Passive abort and active abort share states but free resources in different cases; wrong path selection can double-free or skip `smc_conn_free()`.

## Test/build signals

- Close tests should cover active close from `SMC_INIT`, `SMC_LISTEN`, `SMC_ACTIVE`, all app/peer close-wait states, and abort states.
- Half-close tests should verify `SHUT_WR` sends send-done and keeps receive side usable until peer close.
- Passive close tests should inject CDC peer send-done, peer closed, and peer abort flags in different local states.
- Data-drain tests should close with pending corked data, unread received data, linger enabled/disabled, and interrupted waits.
- Concurrency tests should race close with TX work, CDC receive close work, listen accept work, and CLC socket release.
