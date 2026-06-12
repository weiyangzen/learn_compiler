# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/11n_rxreorder.h

## Purpose

This header defines mwifiex RX reorder constants, flags, and function declarations for 802.11n BlockAck receive-side sequencing and BA control.

## Important APIs/Data Structures

- Timer constants `MIN_FLUSH_TIMER_MS`, `MIN_FLUSH_TIMER_15_MS`, and `MWIFIEX_BA_WIN_SIZE_32` control reorder flush timing.
- Packet and sequence constants include `PKT_TYPE_BAR`, `MAX_TID_VALUE`, and `TWOPOW11`.
- BlockAck bit positions and masks include TID, AMSDU support, window size, DELBA TID, DELBA initiator, and immediate BlockAck values.
- `enum mwifiex_rxreor_flags` defines `RXREOR_FORCE_NO_DROP` and `RXREOR_INIT_WINDOW_SHIFT`.
- `mwifiex_reset_11n_rx_seq_num()` resets per-TID sequence tracking to `0xff`.
- Prototypes expose reorder packet processing, BA table deletion, ADDBA/DELBA command builders, cleanup, lookup, flag update, BA timeout, response handling, and RXBA sync handling.

## Control Flow

- RX processing enters through `mwifiex_11n_rx_reorder_pkt()` using sequence number, TID, transmitter address, packet type, and payload.
- ADDBA/DELBA command paths use the declared command builders and response handlers to synchronize firmware and local reorder state.
- Cleanup paths call `mwifiex_11n_cleanup_reorder_tbl()` and reset sequence tracking.
- Power-management or coexistence paths can call `mwifiex_update_rxreor_flags()` to change reorder behavior across active tables.

## Dependencies

- Depends on mwifiex core types, firmware command structures, and `mwifiex_rx_reorder_tbl`.
- Uses kernel `memset()` and fixed-width integer types through common include context.
- Constants must align with IEEE 802.11 BlockAck field encodings and mwifiex firmware packet types.

## Integration Points

- Included by `11n.h`, making RX reorder declarations part of the general mwifiex 11n interface.
- Shared constants are consumed by both reorder implementation and BA table logic in `11n.c`.
- Firmware event dispatchers rely on these prototypes for BA timeout and RXBA sync processing.

## Risks

- `MAX_TID_VALUE` and `TWOPOW11` encode sequence-space math; changes would affect wraparound filtering.
- The header declares both `mwifiex_11n_get_rxreorder_tbl()` and `mwifiex_11n_get_rx_reorder_tbl()`; only the underscored form is implemented in the inspected file, so the similarly named declaration may depend on another source or be stale.
- Flag semantics are subtle: force-no-drop and init-window-shift alter duplicate/stale packet handling.
- `mwifiex_reset_11n_rx_seq_num()` assumes the all-ones byte pattern equals `MWIFIEX_DEF_11N_RX_SEQ_NUM`.

## Test/Build Signals

- Build signal: declaration/implementation mismatches surface during full mwifiex link.
- Runtime signal: BAR handling, DELBA cleanup, reorder timer flushes, and RXBA sync events exercise the constants in this header.
- Static signal: sparse/compiler checks can detect callers using the wrong lookup prototype if no implementation is linked.
