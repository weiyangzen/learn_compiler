# Research: sources/linux/net/smc/smc_tx.h

## Purpose

`smc_tx.h` declares the SMC send-side interface and provides the inline helper used to measure bytes prepared but not yet transferred to the peer.

## Important APIs and Data Structures

- `smc_tx_prepared_sends()` computes pending prepared send-buffer data from `tx_curs_sent` to `tx_curs_prep`.
- `smc_tx_sendmsg()` sends userspace data through an SMC socket.
- `smc_tx_sndbuf_nonempty()`, `smc_tx_pending()`, and `smc_tx_work()` drive send-buffer consumption.
- `smc_tx_sndbuf_nonfull()` wakes producers when send-buffer space opens.
- `smc_tx_consumer_update()` advertises receive consumer cursor progress.
- `smcd_tx_ism_write()` exposes SMC-D write support to other SMC code.

## Control Flow

The inline helper snapshots sent and prepared cursors, then returns their ring difference over the send buffer length. The rest of the header is declarations implemented in `smc_tx.c`.

## Dependencies

The header depends on socket types, SMC socket/connection definitions, and CDC cursor helper declarations from `smc_cdc.h`.

## Integration Points

SMC socket operations use the sendmsg entry point. CDC and close paths call the pending/nonempty helpers. RX code calls `smc_tx_consumer_update()` after receive consumption. SMC-D CDC paths can reuse `smcd_tx_ism_write()` for signaling writes.

## Risks

`smc_tx_prepared_sends()` assumes cursor snapshots are coherent enough for the caller's locking context. It is used as a gate before transmission and corking decisions, so stale or inconsistent cursor state can suppress sends or trigger unnecessary work.

## Test and Build Signals

Build coverage is tied to `CONFIG_SMC`. Runtime signals include correct prepared-byte counts during wraparound, proper producer wakeups when space opens, and successful TX/RX cursor update exchange under traffic.
