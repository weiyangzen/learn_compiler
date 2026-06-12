# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/tx.c

## Purpose

This file implements the DVM transmit path for legacy iwlwifi devices. It builds firmware `REPLY_TX` commands from mac80211 SKBs, handles hardware crypto fields, manages AMPDU aggregation queues and state transitions, reclaims transmitted frames, and converts firmware TX/BA responses back into mac80211 status.

## Important APIs/data structures

- Main outbound API: `iwlagn_tx_skb()`.
- Aggregation APIs: `iwlagn_tx_agg_start()`, `iwlagn_tx_agg_oper()`, `iwlagn_tx_agg_stop()`, and `iwlagn_tx_agg_flush()`.
- Receive-side completion APIs: `iwlagn_rx_reply_tx()` and `iwlagn_rx_reply_compressed_ba()`.
- Helpers build protection, basic flags, rates, and crypto fields in `struct iwl_tx_cmd`.
- Driver state is centered on `priv->tid_data[sta_id][tid]`, aggregation state, `next_reclaimed`, queue-to-mac80211 mappings, and station pending-frame counters.

## Control flow

`iwlagn_tx_skb()` validates RF-kill/station state, optionally appends Notice of Absence data to probe responses, allocates a transport TX command, fills firmware TX metadata, assigns sequence numbers under `sta_lock`, chooses either the mac80211 queue or an aggregation queue, and submits through `iwl_trans_tx()`. Aggregation start allocates a hardware queue and either starts immediately or waits for the old queue to drain; operational setup enables the transport queue and updates link-quality aggregation limits. Stop/flush paths disable and deallocate aggregation queues after reclaim conditions are met. TX responses reclaim SKBs, free command buffers, update mac80211 status, track error counters, and handle passive-channel or RF-kill flush cases. Compressed BA responses reclaim aggregate frames, mark AMPDU status, and report acknowledged counts.

## Dependencies

The file depends on mac80211 SKB/status APIs, IEEE 802.11 frame parsing, DVM station/TID state from `dev.h`, firmware command definitions from DVM headers, transport TX queue operations, rate helpers, hardware crypto helpers, and Bluetooth coexistence parameters.

## Integration points

mac80211 calls into this path for normal TX and AMPDU lifecycle callbacks. The transport owns command allocation, queue enable/disable, and reclaim. Station sleep handling integrates with `ieee80211_sta_block_awake()`. Link-quality updates use `iwl_send_lq_cmd()`, while error paths may schedule `priv->tx_flush`.

## Risks

Aggregation state and sequence counters are protected by `sta_lock`; missing locking risks mismatched queue IDs, duplicate sequence numbers, or premature BA callbacks. `info->driver_data` stores transport command ownership, so every reclaim/drop path must free it exactly once. Firmware can return inconsistent BA counts or queue mappings, and the file handles some of those cases defensively. The `iwlagn_tx_agg_start()` path returns early on `iwl_sta_tx_modify_enable_tid()` failure without deallocating the just-allocated queue, which is worth auditing in context.

## Test/build signals

Build signals include DVM TX object compilation against mac80211 and transport APIs. Runtime signals include successful unicast/mgmt TX status, correct pending-frame unblocking for sleeping stations, AMPDU start/stop callbacks, `reply_tx_stats` and `reply_agg_tx_stats` counters, compressed BA handling, and no queue mismatch warnings under sustained aggregation traffic.
