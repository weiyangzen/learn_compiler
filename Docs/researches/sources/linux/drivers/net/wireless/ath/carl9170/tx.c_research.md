# Research: sources/linux/drivers/net/wireless/ath/carl9170/tx.c

## Purpose
`tx.c` implements carl9170 transmit preparation, queueing, firmware memory accounting, TX status reconciliation, A-MPDU scheduling, BAR acknowledgement handling, and beacon upload. It is the mac80211 `tx` operation backend and converts mac80211 SKBs into carl9170 firmware/hardware superframes.

## Important APIs and Data Structures
External entry points include `carl9170_op_tx()`, `carl9170_tx_scheduler()`, `carl9170_tx_process_status()`, `carl9170_tx_status()`, `carl9170_tx_callback()`, `carl9170_tx_drop()`, `carl9170_tx_janitor()`, and `carl9170_update_beacon()`. Important structures are `_carl9170_tx_superframe`, `_carl9170_tx_superdesc`, `_ar9170_tx_hwdesc`, `carl9170_tx_info`, `carl9170_sta_tid`, per-queue `sk_buff_head`s, firmware memory bitmap/cookies, and mac80211 `ieee80211_tx_info`.

## Control Flow
`carl9170_op_tx()` validates driver state, pushes the firmware superframe header, fills queue/vif/encryption/A-MPDU metadata, accounts the frame against per-queue limits, and either inserts it into a TID aggregation queue or a normal pending queue. `carl9170_tx()` drains pending queues, allocates firmware memory cookies, handles sleeping-station filtering, tracks BARs, moves SKBs to status queues, takes a second reference for the URB/status race, and calls `carl9170_usb_tx()`.

TX completion is split: USB completion calls `carl9170_tx_callback()` to release the URB-side reference, while firmware TX status calls `carl9170_tx_process_status()` to find the SKB by cookie, release device memory, fill retry rate status, set ACK/failure flags, update A-MPDU statistics, unblock power-save stations, and release the status-side reference. The A-MPDU scheduler orders frames by sequence number within a BA window, applies shared rates, sets immediate-BA on the last aggregate frame, and splices prepared frames into hardware pending queues.

## Dependencies
The file depends on mac80211 TX control/status APIs, Linux SKB queues and atomics, `carl9170.h`, `hw.h`, `cmd.h`, descriptor constants from `wlan.h`, USB submission from `usb.c`, RX-side BAR completion from `rx.c`, and firmware/register helpers for beacon upload and asynchronous register writes.

## Integration Points
This is the core integration point between mac80211 transmit callbacks and the carl9170 USB transport. It feeds `usb.c` with ready SKBs, receives firmware status through `rx.c`, interacts with station aggregation/private state, and updates beacon memory used by firmware pre-TBTT handling. Queue stop/wake behavior is visible to mac80211 and therefore affects system-wide transmit backpressure.

## Risks
Cookie lifetime and `kref` ownership are critical because USB completion and firmware status race. Firmware memory accounting must match SKB length and cookie release exactly or queues can wedge. A-MPDU sequence-window logic is sensitive to out-of-order frames. The file documents hardware limitations around QoS versus aggregation and deliberately maps queues conservatively. This snapshot also has apparent syntax/build anomalies, including duplicated macro text inside a `BUILD_BUG_ON` expression, so compile validation is a primary risk signal.

## Test and Build Signals
Build checks should cover carl9170 with aggregation enabled and disabled. Runtime tests should exercise single-frame TX, TX status timeouts, queue stop/wake, sleeping station filtering, BAR/BA status, A-MPDU formation and teardown, and beacon update submission. Useful signals include `tx_dropped`, `tx_ack_failures`, delayed janitor restarts, successful `ieee80211_tx_status_irqsafe()` feedback, and absence of stuck `tx_status` queue entries.
