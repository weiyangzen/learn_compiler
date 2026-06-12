# Research: sources/linux/net/smc/smc_cdc.c

## Purpose

`smc_cdc.c` implements Connection Data Control handling. CDC messages carry producer/consumer cursors, flow-control flags, urgent-data state, failover validation, and close/abort indicators between peers. The file handles CDC send completion, posting CDC messages over SMC-R work requests or SMC-D ISM writes, receiving CDC messages from RDMA completions or ISM tasklets, updating buffer counters, and triggering TX/RX/close wakeups.

## Important APIs/data structures

- `smc_cdc_get_slot_and_msg_send()` is the main public send entry point. It selects SMC-D direct CDC send or SMC-R work-request send.
- `smc_cdc_msg_send()` serializes `conn->local_tx_ctrl` into a wire CDC message, posts it via `smc_wr_tx_send()`, and updates pending TX accounting.
- `smcd_cdc_msg_send()` builds the SMC-D CDC format and writes it into peer DMB memory with `smcd_tx_ism_write()`.
- `smcr_cdc_msg_send_validation()` sends a validation CDC message during failover or link move scenarios.
- `smc_cdc_wait_pend_tx_wr()` waits until all pending CDC work requests complete.
- `smcd_cdc_rx_init()` initializes the SMC-D receive tasklet.
- `smc_cdc_init()` registers the SMC-R CDC RX handler with the WR receive dispatch table.
- `struct smc_cdc_tx_pend` records the connection, sent cursor, piggybacked cursor, and CDC sequence number for completion-time accounting.

## Control flow

On SMC-R send, `smc_cdc_get_slot_and_msg_send()` validates the link group, holds the current link, obtains a WR slot with `smc_cdc_get_free_slot()`, and takes `conn->send_lock`. If the connection's link changed after taking a slot, it drops the slot/link and retries once. `smc_cdc_msg_send()` snapshots pending cursor state, increments the CDC sequence number, converts the host CDC message to network byte order, increments `cdc_pend_tx_wr`, and posts the WR. On post failure it rolls back sequence and pending counters.

SMC-R send completion enters `smc_cdc_tx_handler()`. On successful completion it computes newly confirmed bytes from the pending cursor, adds them back to `sndbuf_space`, advances `tx_curs_fin` and `local_tx_ctrl_fin`, and records the completed CDC sequence. It decrements pending CDC work requests and either schedules further pending TX or marks `tx_in_release_sock` if the user owns the socket lock. It wakes waiters and write-space waiters as needed.

SMC-D send does not use WR slots. `smcd_cdc_msg_send()` writes a compact CDC header into peer memory. If no-copy DMB sharing is not active, it treats transmitted data as locally confirmed immediately and frees send-buffer space. In no-copy mode, send-buffer space is freed later when the peer's consumer cursor arrives.

SMC-R receive uses `smc_cdc_rx_handler()`, registered by message type `SMC_CDC_MSG_TYPE`. It validates message size, looks up the connection by alert token in the link group, ignores out-of-sync or old sequence messages, handles failover validation specially, and otherwise calls `smc_cdc_msg_recv()`. SMC-D receive is tasklet-driven: `smcd_cdc_rx_tsklet()` copies CDC cursors out of the DMB and feeds the same receive action path.

`smc_cdc_msg_recv_action()` is the core receive state update. It converts the peer CDC message to host state, computes consumer cursor movement to free peer RMB space, handles SMC-D no-copy send-buffer freeing, computes producer cursor movement to add to `bytes_to_rcv`, handles urgent data, wakes readers, schedules pending TX when consumer updates or cursor-update requests arrive, and queues close work if peer close/send-done/abort flags are present.

## Dependencies

CDC send depends on `smc_wr` for SMC-R WR slots and completion callbacks, `smc_ism` for SMC-D memory writes, `smc_tx` for pending send scheduling and write-space wakeups, `smc_rx` for receive-side data readiness assumptions, and `smc_close` for close workqueue integration. It uses cursor conversion helpers and connection structures from `smc.h`/`smc_cdc.h`.

## Integration points

- TX code updates local cursors and asks CDC to send cursor/state updates.
- RX code consumes `bytes_to_rcv` and updates consumer cursors that are piggybacked in outgoing CDC messages.
- Close code sets CDC connection-state flags and calls CDC send paths.
- RDMA receive dispatch calls `smc_cdc_rx_handler()` for type `0xFE`.
- ISM interrupt handling schedules the tasklet initialized here for SMC-D receive-side CDC processing.
- Link failover validation uses the CDC sequence number and `failover_validation` flag to detect out-of-sync replay conditions.

## Risks

- Cursor arithmetic and atomic counter updates must stay ordered with memory barriers; mistakes can violate buffer-space invariants.
- `smc_cdc_msg_validate()` treats unexpected validation sequence differences as fatal and queues abort work; incorrect sequence comparisons could unnecessarily kill connections.
- SMC-D tasklet casts `struct smcd_cdc_msg` to `struct smc_cdc_msg` for common receive handling; this relies on conversion helpers checking `conn->lgr->is_smcd`.
- Link switching in `smcr_cdc_get_slot_and_msg_send()` retries only once; repeated link churn returns `-ENOLINK`.
- Urgent data handling decrements received-byte accounting when `SOCK_URGINLINE` is off; off-by-one errors can desynchronize user-visible data and cursors.
- Close work is queued from CDC receive context with a socket reference; missed `sock_put()` handling would leak or prematurely free sockets.

## Test/build signals

- Build should cover SMC-R and SMC-D code paths, including targets with and without native atomic64 cursor access.
- Runtime tests should verify send-buffer space recovery after SMC-R completions, SMC-D no-copy consumer cursor recovery, reader wakeups on producer cursor movement, writer wakeups on consumer cursor movement, and correct behavior of cursor wrap-around.
- Close tests should confirm peer send-done, peer closed, and peer abort CDC flags queue the expected close work and set shutdown/error state.
- Failover tests should exercise validation CDC messages with old, matching, and unexpected sequence numbers.
