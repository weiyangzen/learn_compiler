# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_rx.c

## Purpose
`dp_rx.c` implements the common ath12k RX datapath support: RXDMA buffer refill, RX and monitor ring allocation, REO queue/TID lifecycle, AMPDU setup/teardown, PN replay offload configuration, decapsulation into mac80211 formats, RX status filling, fragment support, and pdev/base cleanup.

## Important APIs/data structures
Important exports include `ath12k_dp_rx_bufs_replenish()`, `ath12k_dp_rx_peer_tid_setup()`, `ath12k_dp_rx_ampdu_start()`, `ath12k_dp_rx_ampdu_stop()`, `ath12k_dp_rx_peer_pn_replay_config()`, `ath12k_dp_rx_h_undecap()`, `ath12k_dp_rx_h_ppdu()`, `ath12k_dp_rx_deliver_msdu()`, `ath12k_dp_rx_alloc()`, `ath12k_dp_rx_free()`, `ath12k_dp_rx_htt_setup()`, and monitor attach helpers. Main state includes `ath12k_dp_rx_tid`, `ath12k_dp_rx_tid_rxq`, REO command lists, RX descriptor info, HAL RX descriptor data, and skb RX control blocks.

## Control flow
RX refill obtains free descriptor objects, allocates aligned skbs, DMA-maps them, writes buffer address descriptors to a HAL source ring, and recycles unused descriptors. REO setup finds a peer, assigns an architecture-specific reorder queue, records active TID state, preallocates delete/update list elements, and either updates REO LUTs or sends WMI reorder setup. Delete callbacks queue cache flushes and free descriptors after HAL REO status. Packet flow extracts descriptor data, computes PPDU/rate/channel status, undecaps native-wifi/raw/Ethernet frames as needed, and delivers through `ieee80211_rx_napi()`.

## Dependencies
The file uses `core.h`, `debug.h`, `hw.h`, `dp_rx.h`, `dp_tx.h`, `peer.h`, `dp_mon.h`, and debugfs stats headers. It relies on HAL ops for descriptor access, `ath12k_dp_arch_*` hooks for REO and fragment handling, WMI reorder setup, mac80211 status APIs, Linux DMA/skb/timer/list/spinlock primitives, and FIPS state for fragment setup.

## Integration points
It provisions RX rings later configured through HTT, initializes monitor pdev state used by `dp_mon.c`, consumes peer state from `dp_peer.c`, and uses hardware parameters from `hw.h` to choose RXDMA1, monitor status, RX MAC buffer, and REO LUT behavior.

## Risks
DMA/skb ownership, partial refill failures, REO command callback ordering, and lock transitions around timer deletion are high-risk. MLO primary-link filtering means reorder/fragment state exists only on selected links. Decapsulation must match descriptor flags exactly, especially for PN validation, multicast, EAPOL, stripped IV/MIC/ICV, and raw fragments.

## Test/build signals
Signals include successful RX under traffic, AMPDU start/stop without reorder leaks, no REO cache flush backlog growth, correct 802.3 fast RX only for eligible packets, stable fragment timeout cleanup, and no warnings for invalid native-wifi header length or unsupported encryption types.
