# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tx.c

## Purpose
This file implements the MLD transmit datapath for Intel iwlwifi: TX queue allocation/removal, frame-to-firmware TX command construction, TSO/A-MSDU segmentation, mac80211 TXQ draining, TX response processing, queue reclaim, station queue flushing, station-mask updates, and compressed block-ack notification handling.

## Important APIs/Data Structures
- `iwl_mld_tx_skb()` and `iwl_mld_tx_from_txq()` are the main entry points for pushing SKBs to firmware-backed transport queues.
- `iwl_mld_add_txq_list()`, `iwl_mld_add_txqs_wk()`, `iwl_mld_ensure_queue()`, and `iwl_mld_remove_txq()` manage mac80211 TXQ to firmware queue lifetime.
- `iwl_mld_fill_tx_cmd()` builds `struct iwl_device_tx_cmd` and `struct iwl_tx_cmd`, including headers, rate flags, encryption flag, offload assistance, and priority flags.
- `iwl_mld_get_tx_queue_id()` maps a packet to a firmware queue, with separate logic for station TXQ, AP/IBSS broadcast/multicast, P2P device, monitor, station off-channel, and NAN.
- `iwl_mld_handle_tx_resp_notif()` and `iwl_mld_handle_compressed_ba_notif()` translate firmware completion notifications back into `ieee80211_tx_info` status and mac80211 completion callbacks.
- `struct iwl_scd_queue_cfg_cmd`, `struct iwl_tx_path_flush_cmd`, `struct iwl_tx_resp`, and `struct iwl_compressed_ba_notif` are the firmware command/notification contracts.

## Control Flow
Queue creation starts when an `iwl_mld_txq` is placed on `mld->txqs_to_add`; `iwl_mld_add_txq_list()` allocates a transport queue via `iwl_trans_txq_alloc()`, records the firmware queue ID, publishes the `fw_id_to_txq` RCU pointer, removes the pending list entry, and immediately drains queued frames if allocation succeeded.

Transmit flow drains mac80211 TXQs in `iwl_mld_tx_from_txq()`. The `tx_request` atomic limits concurrent drainers while allowing a second pass if another producer raced with an empty check. Each dequeued SKB goes through `iwl_mld_tx_skb()`, which chooses direct MPDU transmit or TSO segmentation. `iwl_mld_tx_mpdu()` chooses the firmware queue, allocates a transport TX command, optionally appends P2P NoA data to probe responses, fills command metadata, clears the status/control portions of `ieee80211_tx_info`, stores the command pointer in `driver_data[1]`, and calls `iwl_trans_tx()`.

Completion flow reclaims SKBs from transport using the sequence number reported by firmware. For single-frame TX responses, `iwl_mld_handle_tx_resp_notif()` validates notification size, reclaims the queue, frees per-SKB TX command storage, sets ACK/failure status, converts the hardware rate back to mac80211 rate fields, reports time-sync frames specially, and updates antenna fallback and MPDU counters. Compressed BA notifications reclaim aggregate queue entries and account transmitted MPDUs for the reported station.

## Dependencies
- mac80211 TX structures and helpers: `struct ieee80211_txq`, `struct ieee80211_tx_info`, `ieee80211_tx_dequeue()`, `ieee80211_tx_status_skb()`, TX rate flags, link/VIF state, and MLO link selection.
- iwlwifi MLD state from `mld.h`, station helpers from `sta.h`, command helpers from `hcmd.h`, and interface helpers from `iface.h`.
- Transport APIs: `iwl_trans_txq_alloc()`, `iwl_trans_txq_free()`, `iwl_trans_alloc_tx_cmd()`, `iwl_trans_tx()`, `iwl_trans_reclaim()`, and TX command freeing.
- Firmware APIs from `fw/api/tx.h`, `rs.h`, `txq.h`, `datapath.h`, and `time-event.h`.
- Optional networking support under `CONFIG_INET` and `CONFIG_IPV6` for checksum offload and TSO segmentation.

## Integration Points
- mac80211 calls into the MLD TX path through driver TXQ operations and SKB transmission paths.
- Firmware queue configuration is driven by `SCD_QUEUE_CONFIG_CMD`; station flushing uses `TXPATH_FLUSH`; normal transmit uses `TX_CMD`.
- Rate-control and injection integrate through mac80211 `control.rates`, `IEEE80211_TX_CTRL_RATE_INJECT`, and firmware rate flag conversion helpers.
- P2P/AP integration appears in probe response NoA insertion and AP/IBSS multicast/broadcast queue selection.
- Low-latency accounting is updated when frames are queued to transport.

## Risks
- Queue lifetime is concurrency-sensitive: `fw_id_to_txq` is RCU-published, allocation/removal uses both wiphy locking and `add_txqs_lock`, and TX draining uses an atomic state machine.
- `info->control` is intentionally invalidated after command fill; future edits must not read it after the status/driver data reset.
- Firmware notification validation is critical because reclaim indices and queue IDs come from firmware and can otherwise corrupt queue accounting.
- TSO/A-MSDU sizing depends on station aggregation limits, SKB fragment limits, TCP/IP header layout, checksum capabilities, and `CONFIG_INET`; fallback paths must consume/free SKBs correctly.
- Some frames are deliberately dropped for invalid off-channel/ROC contexts; changing queue selection can leak invalid frames to firmware.

## Test/Build Signals
- Build coverage requires `CONFIG_IWLWIFI`, the MLD driver objects, and networking options that exercise both `CONFIG_INET` and non-`CONFIG_INET` code paths.
- Runtime signals include `IWL_DEBUG_TX`, `IWL_DEBUG_TX_QUEUES`, and `IWL_DEBUG_TX_REPLY` messages, firmware `IWL_FW_CHECK()` diagnostics, mac80211 TX status, and queue flush responses.
- Useful scenarios include TXQ allocation under HE/EHT stations, firmware restart during queued traffic, injected-rate management frames, AP multicast/broadcast traffic, off-channel P2P/NAN traffic, TSO traffic, BA reclaim, and station removal racing with TX response.
