# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.c

## Purpose
This file implements Wi-Fi 7 RX datapath processing, including normal REO destination RX, REO/WBM error handling, RX fragment defragmentation and reinjection, REO queue command helpers, RXDMA ring filter configuration, and MPDU validity checks.

## Important APIs and Data Structures
- `ath12k_wifi7_dp_rx_process()` drains normal REO destination rings and delivers MSDUs.
- `ath12k_wifi7_dp_rx_process_err()` handles REO exception rings.
- `ath12k_wifi7_dp_rx_process_wbm_err()` handles WBM release error rings.
- `ath12k_wifi7_dp_reo_cmd_send()`, `ath12k_wifi7_dp_reo_cache_flush()`, and `ath12k_wifi7_peer_rx_tid_reo_update()` send and track REO commands.
- `ath12k_wifi7_dp_rx_assign_reoq()` allocates and initializes REO queue descriptors.
- `ath12k_wifi7_peer_rx_tid_qref_setup()` and reset manage REO queue reference LUT entries.
- `ath12k_dp_rxdma_ring_sel_config_qcn9274()`, `_wcn7850()`, and `_qcc2072()` program RXDMA TLV filters.

## Control Flow
Normal RX starts by draining `reo_dst_ring[ring_id]`, retrieving RX descriptors through hardware cookie conversion or manual lookup, unmapping DMA, recording per-device used descriptors, and queuing MSDUs. It then replenishes per-device RX buffers and processes queued packets: each MSDU has descriptor fields extracted, scatter buffers coalesced if needed, PPDU/MPDU status applied, undecapsulation performed, and the skb delivered through common RX delivery.

Error RX has two main paths. REO exception processing parses link descriptors, returns idle link descriptors when dropping, and handles only supported fragmented single-MSDU cases for local devices. WBM error processing parses release descriptors, groups scatter continuations, restores source link ids, and dispatches REO or RXDMA error handling. Fragment handling stores per-TID fragments, validates sequence/PN continuity, verifies TKIP MIC when needed, builds a defragmented skb, and reinjects it through the REO entrance ring.

REO command flow builds HAL command descriptors, sends them through the REO command ring, optionally stores callback state in `dp->reo_cmd_list`, and later `ath12k_wifi7_dp_rx_process_reo_status()` matches completion command numbers and invokes callbacks.

## Dependencies
The file depends on Wi-Fi 7 HAL RX descriptor helpers for QCN9274/WCN7850/QCC2072, common ath12k RX/TX helpers, peer lookup and peer security state, DMA mapping, NAPI, mac80211 RX status flags, REO/TCL/WBM ring definitions, and hardware group mappings for multi-device operation.

## Integration Points
`dp.c` dispatches normal RX, REO error, WBM error, and REO status rings to this file. Peer setup/teardown code uses the REO queue and TID helper callbacks installed in `ath12k_wifi7_dp_arch_ops`. Key install paths use `ath12k_wifi7_dp_setup_pn_check_reo_cmd()`. Chip hardware setup uses the RXDMA ring selection configuration functions.

## Risks
Descriptor retrieval depends on hardware cookie conversion but has manual fallback; bad cookies cause drops and warnings. Multi-device hardware group mapping must be correct or buffers can be replenished on the wrong device. Fragment state is protected by `dp_lock` and timer interactions, making cleanup ordering important. Several duplicate-looking lines and TODOs indicate areas needing review. Error paths drop many cases intentionally, including unsupported dynamic fragmentation across partner devices and PN failures.

## Test and Build Signals
Exercise normal RX, scatter/coalesced MSDUs, CAC drop behavior, multicast and encrypted traffic, REO null queue descriptor errors, RXDMA TKIP MIC errors, fragmented protected frames, REO command completions, and RXDMA filter setup for all three chip families. Build validation should catch HAL descriptor layout and callback signature mismatches.
