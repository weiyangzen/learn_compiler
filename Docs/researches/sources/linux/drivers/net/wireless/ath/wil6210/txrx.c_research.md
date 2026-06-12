# Research: sources/linux/drivers/net/wireless/ath/wil6210/txrx.c

## Purpose

`txrx.c` implements the shared transmit/receive packet path for the wil6210 driver and provides the legacy DMA backend for `struct wil_txrx_ops`. It owns legacy vring allocation/free, RX buffer posting and reaping, TX descriptor generation, TSO/checksum offload setup, TX completion, netdev queue backpressure, EAPOL rekey handling, and packet delivery into the Linux network stack.

## Important APIs and Data Structures

- Module parameters and globals: `rx_align_2`, `rx_large_buf`, and `drop_if_ring_full` alter RX buffer layout, RX buffer size, and TX queue behavior.
- Legacy ring lifecycle: `wil_vring_alloc()`, `wil_vring_free()`, `wil_rx_init()`, `wil_rx_fini()`, `wil_vring_init_tx()`, `wil_vring_init_bcast()`, and `wil_tx_vring_modify()` allocate coherent descriptor rings, track `struct wil_ctx`, and configure firmware rings through WMI.
- RX entry points: `wil_rx_handle()`, `wil_netif_rx_any()`, and `wil_netif_rx()` reap DMA-completed buffers, validate/decrypt/reorder packets, bridge AP-local traffic, and submit SKBs through GRO or `netif_rx()`.
- TX entry points: `wil_start_xmit()`, `wil_tx_complete()`, `wil_update_net_queues()`, and `wil_update_net_queues_bh()` select rings, enqueue descriptors, process completions, and stop/wake netdev queues.
- Backend registration: `wil_init_txrx_ops_legacy_dma()` fills `wil->txrx_ops` with legacy implementations while leaving generic TX selection in this file usable by EDMA too.
- Security helpers: `reverse_memcmp()`, `wil_rx_crypto_check()`, `wil_rx_error_check()`, `wil_tx_complete_handle_eapol()`, and `wil_enable_tx_key_worker()` implement replay checks and split-rekey sequencing.

## Control Flow

Legacy RX initialization sets `wil->rx_buf_len`, allocates `wil->ring_rx`, asks firmware to add the RX chain, then posts SKBs with `wil_rx_refill()`. NAPI calls `wil_rx_handle()`, which repeatedly calls `wil_vring_reap_rx()` until quota is exhausted, handles monitor-mode delivery directly, otherwise hands data frames to `wil_rx_reorder()`, and finally refills the ring.

`wil_vring_reap_rx()` checks descriptor ownership, detaches the SKB, copies the RX descriptor into `skb->cb`, unmaps DMA, validates MID/CID and length, updates per-station MCS stats, optionally prepends radiotap, handles non-data/BAR frames, applies checksum state, removes SNAP padding when `rx_align_2` is active, and returns a complete SKB.

TX starts at `wil_start_xmit()`. It rejects packets if firmware or the VIF is not ready, selects a TX ring according to interface type, unicast/multicast destination, PBSS/AP broadcast support, and multicast-to-unicast policy, then calls `wil_tx_ring()`. `wil_tx_ring()` serializes on the ring lock and dispatches to either `__wil_tx_ring()` or `wil->txrx_ops.tx_ring_tso()`. Descriptor writes are ordered with `wmb()` before advancing the software head and ringing the hardware tail register.

TX completion for legacy DMA is descriptor-driven. `wil_tx_complete()` scans from `swtail` until the last fragment descriptor has `TX_DMA_STATUS_DU`, unmaps each descriptor, accounts packets/errors/latency, handles EAPOL M4 completion, consumes the SKB, clears context, advances the tail, and wakes net queues if descriptors became available.

## Dependencies

The file includes Linux Ethernet/IP/VLAN/prefetch/radiotap headers plus `wil6210.h`, `wmi.h`, `txrx.h`, `trace.h`, and `txrx_edma.h`. It relies on common driver state in `struct wil6210_priv`, `struct wil6210_vif`, `struct wil_ring`, `struct wil_ring_tx_data`, `struct wil_sta_info`, and `struct wil_txrx_ops`; descriptor bit layouts and SKB control-buffer helpers come from `txrx.h` and `txrx_edma.h`.

Firmware integration is through WMI calls and helpers declared in the listed headers, including `wmi_rx_chain_add()`, `wmi_call()`, `wmi_add_cipher_key()`, `wil_addba_tx_request()`, and `wmi_addba_rx_resp()`. RX aggregation integration is through `wil_rx_reorder()` and `wil_rx_bar()`, while interrupt/NAPI code calls `wil_rx_handle()` and `wil_tx_complete()`.

## Integration Points

- Netdev transmit path: `wil_start_xmit()` is the driver-facing TX function declared in `wil6210.h`.
- NAPI RX path: `wil_rx_handle()` is the legacy RX service function and uses `wil_netif_rx_any()` for common post-reorder delivery.
- TX/RX polymorphism: `wil_init_txrx_ops_legacy_dma()` installs function pointers used by generic setup/teardown code elsewhere in the driver.
- EDMA reuse: EDMA code still uses generic helpers from this file, notably `wil_netif_rx_any()`, `wil_netif_rx()`, `wil_tx_complete_handle_eapol()`, `wil_tx_latency_calc()`, `wil_update_net_queues()`, and `reverse_memcmp()`.
- Firmware ring setup: TX and RX initialization send WMI commands/events and store returned hardware tail pointers in `struct wil_ring`.

## Risks

- Ring ownership and memory ordering are fragile: descriptor writes, context clearing, and head/tail updates depend on `wmb()` placement to avoid completion racing partially initialized descriptors.
- `skb->cb` is reused for RX descriptors/status and TX latency timestamps; any new user must not overlap those lifetimes.
- CID recovery for RX descriptors with only 3 CID bits depends on station MAC matching and AP/P2P_GO assumptions.
- Multicast-to-unicast and AP-local bridging duplicate or reroute SKBs, so error paths must maintain correct ownership.
- Replay protection uses per-CID/TID/key PN state and is bypass-sensitive; wrong CID/TID extraction can cause false drops or missed replay detection.
- The file relies on many small inline descriptor helpers and repeated ring arithmetic; future edits should be checked carefully for copy/paste mistakes in descriptor ownership and queue selection paths.

## Test and Build Signals

- Compile coverage should include both legacy and EDMA configurations because this file provides common APIs and the legacy backend.
- Runtime signals include TX/RX packet counters, per-station `wil_net_stats`, `rx_csum_err`, replay/MIC counters, queue stop/wake behavior, and TX latency bins.
- Functional tests should cover legacy RX refill/reap, monitor radiotap delivery, AP multicast/local forwarding, unicast ring selection, TSO and checksum-offload TX, fragmented TX completion, EAPOL split-rekey state transitions, suspend/resume drops, and `drop_if_ring_full`.
- Build coverage should catch descriptor-helper or prototype drift between this file, `txrx.h`, and `wil6210.h`.
