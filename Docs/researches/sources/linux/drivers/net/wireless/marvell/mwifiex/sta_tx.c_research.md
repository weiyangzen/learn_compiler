# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sta_tx.c

## Purpose
`sta_tx.c` builds station-mode firmware transmit descriptors and supports firmware-generated null data packets used for power-save signaling. It is the station-specific TX descriptor layer used by the generic TX path before packets are handed to the bus interface.

## Important APIs/Data Structures
Primary APIs are `mwifiex_process_sta_txpd`, `mwifiex_send_null_packet`, and `mwifiex_check_last_packet_indication`. Important structures include `struct txpd`, `struct mwifiex_txinfo` stored in skb control data, `struct mwifiex_tx_param`, `struct mwifiex_private`, `struct mwifiex_adapter`, and `struct sk_buff`.

## Control Flow
`mwifiex_process_sta_txpd` determines whether the skb is a management frame, computes DMA-alignment padding, pushes space for `txpd`, fills BSS identity, packet length, priority, packet delay, per-priority TX control, requested TX-status token, TDLS flag, and management packet offsets, then pushes interface header room. If power-save/UAPSD is active and this is the last queued packet, it sets the power-management last-packet flag and locks TX. `mwifiex_send_null_packet` allocates a small skb, constructs a null `txpd`, checks connection, surprise removal, port readiness, and outstanding data state, then sends it through the adapter bus `host_to_card` operation. `mwifiex_check_last_packet_indication` reports whether queues and command state allow a last-packet indication.

## Dependencies
The file includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, and `wmm.h`. It depends on WMM queue state, skb control-block helpers from `util.h`, bus `if_ops.host_to_card`, adapter interface type, and power-save adapter flags.

## Integration Points
`txrx.c` calls `mwifiex_process_sta_txpd` for station TX. Power-save handling in event/PM code relies on null packet and last-packet behavior. USB-specific sending uses `priv->usb_port`, while other buses use `MWIFIEX_TYPE_DATA`.

## Risks
Descriptor length/offset calculations must remain consistent with firmware expectations and interface header length. Power-save last-packet logic mutates `tx_lock_flag` and `delay_null_pkt`, so races with command/TX completion could stall queues. Null packet send frees the skb for synchronous success and in-progress paths differently, so bus completion semantics must match return codes.

## Test/Build Signals
Relevant tests are station data TX, management-frame TX, TDLS packet TX, power-save/UAPSD transitions, null packet sending, and USB versus non-USB host-to-card paths. Build should verify descriptor types and constants remain consistent with firmware headers.
