# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_peer.h

## Purpose
`dp_peer.h` declares datapath peer models and lookup/lifecycle APIs for ath12k. It is the contract between firmware peer events, RX/TX datapath, monitor statistics, MLO link handling, and debug statistics.

## Important APIs/data structures
`struct ath12k_dp_link_peer` stores per-link firmware peer identity, vdev, peer IDs, AST hash, pdev/hw link IDs, MLO metadata, authorization state, rate/RSSI duration stats, and optional per-link peer stats. `struct ath12k_dp_peer` stores global peer identity, STA pointer, security type/key state, RCU link-peer array, REO queue buffers, and RX TID state. `struct ath12k_rx_peer_stats` and `struct ath12k_rx_peer_rate_stats` define detailed monitor-derived counters.

## Control flow
The header defines lookup paths by address, pdev/address, vdev/address, AST hash, and peer ID. It also exposes peer map/unmap event entry points, rhashtable initialization, peer create/delete, link peer free, and helper conversion from datapath link peer to `ath12k_link_sta`.

## Dependencies
It includes `dp_rx.h`, so peer structures embed RX TID and REO queue structures. It also depends on HAL rate limits, mac80211 TID counts and STA types, WMI key limits, RCU annotations, rhashtable, and EWMA declarations.

## Integration points
RX and monitor paths use `ath12k_dp_link_peer_find_by_peerid()` and address lookup to attach status to stations. RX aggregation and fragment setup use `dp_peer->rx_tid[]`. Debug statistics use `peer_stats`, `txrate`, RSSI EWMA, and duration fields.

## Risks
The structures combine global peer, link peer, MLO, crypto, and reorder state, so partial initialization can break unrelated datapath features. Array sizes (`ATH12K_NUM_MAX_LINKS`, `ATH12K_GROUP_MAX_RADIO`, TID count) must stay consistent with peer-id index logic and hardware profile limits.

## Test/build signals
Build signals include successful compilation of RX, monitor, peer, and debugfs users. Runtime signals include correct STA/link attribution, stable RX reorder behavior, valid peer stats, and no RCU or lockdep splats during connect/disconnect and MLO link changes.
