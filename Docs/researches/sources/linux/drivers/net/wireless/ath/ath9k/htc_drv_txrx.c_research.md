# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_drv_txrx.c

## Purpose

This file implements the ath9k HTC host transmit and receive data paths. It maps mac80211 queues to firmware endpoints, allocates TX cookies, constructs target TX headers, tracks asynchronous USB completions and firmware TX status, drains timed-out frames, initializes HTC TX/RX queues, computes RX filters, validates HTC RX status, and hands accepted frames to mac80211.

## Important APIs/Data Structures

- `ath9k_htc_tx_start()` translates a mac80211 SKB into a firmware management or data frame by selecting VIF/station indexes, prepending `struct tx_mgmt_hdr` or `struct tx_frame_hdr`, setting crypto/RTS/CTS/AMPDU fields, and calling `htc_send()`.
- `ath9k_htc_txep()` is the HTC TX completion callback; it queues successfully submitted frames by endpoint until firmware status arrives or pushes failed submissions to `tx_failed`.
- `ath9k_htc_txstatus()` consumes WMI TX status batches, finds matching SKBs by endpoint and cookie, converts target status to mac80211 TX status, and wakes queues as thresholds permit.
- `ath9k_htc_tx_cleanup_timer()` reconciles pending status events with late SKBs and times out endpoint queues.
- `ath9k_htc_calcrxfilter()`, `ath9k_host_rx_init()`, `ath9k_rx_tasklet()`, and `ath9k_htc_rxep()` implement host RX filter setup, buffering, validation, postprocessing, power-save beacon handling, and `ieee80211_rx()` delivery.
- Queue and slot state lives in `priv->tx` SKB queues, `priv->tx.tx_slot`, `queued_cnt`, `flags`, and `priv->rx.rxbuf` protected by locks.

## Control Flow

- mac80211 TX first gets a free slot from `ath9k_htc_tx_get_slot()`, then `ath9k_htc_tx_start()` chooses the target VIF and station indexes, prepends the correct target header, selects management/CAB/data endpoint, and sends via HTC.
- HTC transport completion does not immediately finish a successful TX; `ath9k_htc_txep()` stores the SKB on the endpoint queue with a timestamp. Firmware TX status later identifies the frame by endpoint and cookie.
- `ath9k_htc_tx_process()` strips the driver header, clears status, maps ACK/filter/RTS/MCS/HT40/SGI/rate information to mac80211 fields, optionally starts BA negotiation, decrements queued count, clears the slot, removes padding, and calls `ieee80211_tx_status_skb()`.
- Draining sets `ATH9K_HTC_OP_TX_DRAIN`, stops HTC, kills WMI/TX-failed tasklets, processes all endpoint queues as failed/no-status frames, and clears pending TX events.
- RX endpoint callback only enqueues SKBs into preallocated `ath9k_htc_rxbuf` entries and schedules a tasklet. The tasklet validates frame length and key index, converts HTC RX status, drops PHY/error frames as needed, runs common accept/postprocess/rate/RSSI helpers, fills `ieee80211_rx_status`, and hands the SKB to mac80211.

## Dependencies

- Includes `htc.h` for private state, firmware header layouts, WMI status structures, constants, and common ath9k/mac80211 helpers.
- Depends on HTC transport callbacks from `htc_hst.c`, WMI TX status delivery, and endpoint IDs initialized in `htc_drv_init.c`.
- Uses hardware helpers from `hw.c` and `hw-ops.h` for TX queue configuration, RX enable, RX filter/multicast filter, and PCU receive start.
- Uses common ath9k RX/TX helpers for crypto key type, RX acceptance, RX postprocessing, rate mapping, RSSI processing, spectral FFT handling, and queue setup/reset.

## Integration Points

- `htc_drv_main.c` calls TX slot/start helpers from its mac80211 `.tx` callback and calls TX/RX init, cleanup, drain, host RX init, and queue setup during start, stop, reset, and probe.
- `htc_drv_init.c` registers `ath9k_htc_txep()`, `ath9k_htc_beaconep()`, and `ath9k_htc_rxep()` as endpoint callbacks when services are connected.
- WMI TX status events are matched to endpoint queues owned here; mismatches are preserved in `pending_tx_events` until the cleanup timer can retry.
- RX power-save sync queues `ps_work` when a beacon is received while network sleep is enabled, linking RX delivery back to power management in `htc_drv_main.c`.

## Risks

- TX completion is two-phase. If USB completion, firmware status, pending-status retry, and cleanup timer ordering are not handled correctly, frames can leak, double-complete, or keep mac80211 queues stopped.
- Cookies are small per-slot values embedded in target headers; stale or duplicated cookies can match the wrong queued SKB.
- `queued_cnt` and `tx_slot` updates are protected by `tx_lock`; mismatched decrement/clear paths can underflow counts or permanently exhaust slots.
- RX uses a fixed number of preallocated buffer descriptors. If tasklet processing stalls, `ath9k_htc_rxep()` drops incoming frames with "No free RX buffer".
- RX validation relies on target-provided lengths and status; malformed firmware or transport data must be dropped before `skb_pull()` and mac80211 delivery.

## Test/Build Signals

- Build signal: target header/status structures, WMI TX status definitions, and mac80211 TX/RX status flags must compile with this kernel's APIs.
- TX signal: sustained traffic should stop queues at `ATH9K_HTC_TX_THRESHOLD`, wake them when completions reduce `queued_cnt`, and not leak slots under USB failures or missing firmware statuses.
- Aggregation signal: QoS HT data should trigger BA session start from `AGGR_STOP`, move through progress/operational states, and report AMPDU ACK status.
- RX signal: valid data, beacons, PHY errors, decrypt failures, FCS failures, and spectral frames should follow expected accept/drop paths.
- Reset/stop signal: `ath9k_htc_tx_drain()` and `ath9k_rx_cleanup()` should complete without use-after-free of queued SKBs or RX buffers.
