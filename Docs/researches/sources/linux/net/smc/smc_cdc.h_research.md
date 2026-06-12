# Research: sources/linux/net/smc/smc_cdc.h

## Purpose

`smc_cdc.h` defines CDC wire formats, SMC-D CDC formats, cursor conversion helpers, cursor arithmetic, close-state predicates, and CDC send/receive API prototypes. It is the shared contract between data transfer, close handling, RDMA work requests, ISM writes, and socket readiness logic.

## Important APIs/data structures

- `SMC_CDC_MSG_TYPE` identifies CDC messages in the shared WR receive prefix.
- `union smc_cdc_cursor` is the network-byte-order SMC-R cursor format.
- `struct smc_cdc_msg` is the SMC-R CDC wire message, carrying sequence, alert token, producer/consumer cursors, producer flags, and connection state flags.
- `union smcd_cdc_cursor` and `struct smcd_cdc_msg` define the SMC-D compact CDC layout used in DMB memory.
- `smc_cdc_rxed_any_close()` and `smc_cdc_rxed_any_close_or_senddone()` centralize peer close/abort/send-done checks.
- Cursor helpers include `smc_curs_add()`, `smc_curs_copy()`, `smc_curs_copy_net()`, `smcd_curs_copy()`, `smc_curs_diff()`, `smc_curs_comp()`, and `smc_curs_diff_large()`.
- Conversion helpers include `smc_host_cursor_to_cdc()`, `smc_host_msg_to_cdc()`, `smc_cdc_cursor_to_host()`, `smcr_cdc_msg_to_host()`, `smcd_cdc_msg_to_host()`, and `smc_cdc_msg_to_host()`.
- Public send/receive prototypes expose the CDC operations implemented in `smc_cdc.c`.

## Control flow

Callers prepare host-byte-order state in `conn->local_tx_ctrl`. Before SMC-R send, `smc_host_msg_to_cdc()` snapshots the host cursors and converts fields to network byte order. Before host receive processing, `smc_cdc_msg_to_host()` selects the SMC-R or SMC-D conversion path based on `conn->lgr->is_smcd`.

Cursor copying uses atomic64 operations where available. Without atomic64 support, it locks `conn->acurs_lock` while copying the overlaid 64-bit cursor value. Cursor comparison helpers assume ring-buffer cursor semantics with a wrap counter and byte offset. Receive-side cursor conversion refuses to move a host cursor backwards, protecting the local state from old CDC messages.

Close predicates read `conn->local_rx_ctrl.conn_state_flags` and are consumed by close and CDC receive code to decide whether peer close, abort, or send-done state has arrived.

## Dependencies

The header includes `smc.h` for connection, host cursor, and flags; `smc_core.h` for link-group context; and `smc_wr.h` for WR buffer and pending-send types. It also relies on Linux atomic, endian, compiler, and kernel helper APIs.

## Integration points

- `smc_cdc.c` implements all declared CDC functions and uses most inline helpers.
- `smc_close.c` uses close predicates and `smc_cdc_get_slot_and_msg_send()` to transmit close-state flags.
- `af_smc.c` and socket ioctl paths use cursor copy/diff helpers to report queued data and urgent marks.
- TX/RX code outside this subset relies on these cursor helpers to advance and compare buffer positions.
- WR-layer receive registration uses `SMC_CDC_MSG_TYPE` to dispatch CDC messages.

## Risks

- The SMC-R CDC cursor is network byte order, while host cursors are host byte order and SMC-D CDC cursors are compact host/device layout. Mixing conversion paths can silently corrupt cursors.
- `smc_cdc_cursor_to_host()` rejects backward movement but depends on wrap-counter assumptions; wrap from `0xffff` to `0x0000` is handled differently by `smc_curs_diff_large()`.
- The overlaid atomic cursor design requires strict 8-byte alignment and consistent locking on platforms without atomic64.
- SMC-D conversion stores producer flags and connection-state flags in the consumer cursor area, so code that treats SMC-D as SMC-R without helper conversion is unsafe.
- Build-time `BUILD_BUG_ON` checks in the implementation protect sizes, but structure changes here can still break wire compatibility or WR buffer assumptions.

## Test/build signals

- Compile on architectures with different endian bitfield layouts and with/without `ATOMIC64_INIT`.
- Unit-style cursor tests should cover no-wrap, one-wrap, large-diff, backward cursor, and `0xffff` wrap rollover cases.
- Protocol tests should verify SMC-R host-to-wire conversion and SMC-D compact conversion produce matching host CDC state after receive.
- Close-path tests should exercise all combinations of peer abort, peer closed, and peer done-writing flags.
