# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/tx.c

## Purpose
This file implements the Intel MVM op-mode transmit path. It builds firmware TX commands from mac80211 SKBs, handles rate/antenna/crypto/checksum metadata, chooses firmware queues for station and non-station frames, supports TSO/A-MSDU segmentation, processes TX and block-ack notifications, reclaims transport descriptors, reports status back to mac80211, and flushes firmware TX queues.

## Important APIs/data structures
- `iwl_mvm_tx_skb_sta()` and `iwl_mvm_tx_skb_non_sta()` are the main enqueue entry points for station-backed and control/non-station frames.
- `iwl_mvm_set_tx_cmd()`, `iwl_mvm_set_tx_cmd_rate()`, and `iwl_mvm_set_tx_params()` populate old and new firmware TX command formats.
- `iwl_mvm_tx_mpdu()` is the central per-MPDU submit path for station frames, including TID, sequence, TXQ, CSME copy, and statistics bookkeeping.
- `iwl_mvm_rx_tx_cmd()` and `iwl_mvm_rx_ba_notif()` consume firmware completion notifications and reclaim SKBs through `iwl_mvm_tx_reclaim()`.
- `struct iwl_device_tx_cmd`, `struct iwl_tx_cmd_v6_params`, `struct iwl_tx_resp`, `struct iwl_mvm_ba_notif`, `struct iwl_compressed_ba_notif`, `struct iwl_mvm_sta`, and per-TID `struct iwl_mvm_tid_data` are the core state carriers.
- Helper surfaces include `iwl_mvm_hwrate_to_tx_rate()`, `iwl_mvm_max_amsdu_size()`, `iwl_mvm_flush_tx_path()`, `iwl_mvm_flush_sta_tids()`, and `iwl_mvm_flush_sta()`.

## Control flow
The transmit path begins with mac80211-provided SKB control data copied out of `skb->cb`. Non-station frames select an auxiliary, P2P, AP/adhoc CAB/management, monitor, or broadcast/multicast queue, then build a TX command and submit with `iwl_trans_tx()`. Station frames go through `iwl_mvm_tx_skb_sta()`: normal SKBs are sent directly, while GSO SKBs may be segmented by `iwl_mvm_tx_tso()` into MPDUs or A-MSDUs before each segment is handed to `iwl_mvm_tx_mpdu()`.

`iwl_mvm_tx_mpdu()` validates station/TID state, chooses the TID queue, sets or preserves sequence numbers depending on firmware API generation, records queue activity for shared DQA queue updates, prepares status driver data, optionally mirrors data frames to CSME, and submits the command to the transport. Command construction is split by firmware API: new TX API commands mostly let firmware select rates and insert IVs, while legacy commands set rate, retry, crypto, PM timeout, ACK/BAR flags, protection, sequence control, and checksum offload in host-built command fields.

Completions arrive as TX command responses or BA notifications. Single-frame responses reclaim descriptors up to the firmware SSN, fill `ieee80211_tx_info` status fields, toggle failed management antennas, trigger firmware debug collection, update airtime and per-TID `next_reclaimed`, and deliver SKBs to mac80211 unless time-sync handling consumes them. Aggregated responses record per-TID rate and airtime data, while BA notifications perform batched reclaim and AMPDU status reporting. Flush commands use either old queue-mask flushes or new per-station/TID flush responses and reclaim flushed queues as unacked.

## Dependencies
This file depends heavily on mac80211 frame helpers, `struct ieee80211_tx_info`, station/vif private data from MVM, firmware rate and TX command definitions, PCIe transport allocation/reclaim functions, firmware debug triggers, MEI/CSME hooks, time-sync handling, and traffic classification metrics. `CONFIG_INET` gates checksum/TSO details and IPv6 extension-header handling. Several paths branch on firmware capabilities such as the new TX API, TLC offload, checksum support, TX power insertion, and device-family-specific rate/SSN formats.

## Integration points
The file sits between mac80211 and the iwlwifi transport: mac80211 supplies SKBs and station/vif context, MVM maps them to firmware station IDs and TX queues, and the transport owns DMA queue insertion and reclaim. It updates MVM TCM traffic accounting, aggregation state, uAPSD/EOSP behavior, rate-scaling status, firmware debug time points, and MEI coexistence state. Flush and reclaim behavior integrates with station removal, BA session transitions, queue draining, and mac80211 buffered-TID notifications.

## Risks
The highest-risk areas are firmware API bifurcation, per-TID sequence/reclaim synchronization, and SKB lifetime handling after TSO segmentation. A wrong TXQ, station ID, or TID can corrupt queue accounting or reclaim unrelated frames. New-vs-old TX API differences around IV insertion, checksum offload field width, SSN width, and rate control are easy to regress. BA notification parsing is version- and length-sensitive; malformed lengths must stop processing before reading flexible arrays. Error paths after partial segmentation intentionally consume or free SKBs, so ownership changes need careful review.

## Test/build signals
Build signals include successful compilation with `CONFIG_IWLMVM`, `CONFIG_INET`, `CONFIG_IPV6`, and debug variants that expose `iwl_mvm_get_tx_fail_reason()` and aggregation debug text. Runtime signals include clean association traffic, successful management frame exchange, no invalid TXQ/TID warnings, correct AMPDU throughput, successful TSO/A-MSDU traffic, BA notifications reclaiming queues, and no stuck TX queue watchdog events. Focused regression scenarios should cover AP/P2P/monitor non-station frames, offchannel frames, encrypted data, injected rates, firmware flush during station removal, rfkill-adjacent command behavior, and both legacy and new TX API devices.
