# Research: sources/linux/drivers/net/wireless/ath/ath9k/recv.c

## Purpose

`recv.c` implements ath9k receive buffer allocation, descriptor/EDMA queue management, RX filter calculation, receive start/stop, RX tasklet processing, power-save receive handling, descriptor corruption handling, DFS/spectral PHY error routing, RSSI/rate/AMPDU conversion, antenna diversity checks, and airtime accounting.

## Important APIs and Data Structures

- `ath_rx_init()` and `ath_rx_cleanup()` allocate and free RX buffers for legacy DMA or EDMA.
- `ath_calcrxfilter()` computes hardware RX filter bits from opmode, monitor/filter flags, DFS, channel context, dynamic ACK, and chip quirks.
- `ath_startrecv()` and `ath_stoprecv()` start and stop PCU/DMA receive.
- `ath_rx_tasklet()` drains completed RX descriptors, replaces DMA buffers, postprocesses frames, and passes skbs to mac80211.
- EDMA helpers manage high/low priority RX queues and skb FIFO ownership.
- Legacy helpers link descriptors with `ath_rx_buf_link()`, hold one buffer for safe relinking, and work around descriptor corruption.
- Power-save helpers inspect beacons, DTIM/CAB state, PS-Poll data, and auto-sleep conditions.

## Control Flow

Initialization sets `sc_pcu_lock`, computes RX buffer size, and either initializes EDMA queues or allocates descriptor DMA plus one skb/DMA mapping per legacy RX buffer. Starting receive links all legacy descriptors or fills EDMA hardware FIFOs, programs RXDP/RX enable as needed, initializes opmode/filter/BSSID/multicast state, and starts PCU receive.

Stopping receive aborts PCU receive, clears RX filter, stops DMA, flushes RX tasklets in flush mode, removes EDMA buffers or clears the legacy link pointer, and reports reset-worthy RX DMA errors.

The RX tasklet reads TSF once, repeatedly gets the next completed EDMA or legacy buffer, uses the first fragment skb for header and last descriptor for status, preprocesses length/errors/PHY errors/filter/rate/RSSI, allocates and maps a replacement skb before unmapping the completed frame, handles chained fragments, strips RX status, postprocesses crypto status, updates power-save state, antenna diversity, AMPDU flags, debug/rate/airtime stats, dynamic ACK samples, and finally calls `ieee80211_rx()`. The buffer is then requeued to software and relinked to hardware unless flushing. A budget of 512 limits each tasklet pass.

## Dependencies

This file depends on Linux DMA mapping, skbuff APIs, mac80211 RX status APIs, `ath9k.h`, `ar9003_mac.h`, `mac.c` RX descriptor/DMA APIs, common RX accept/rate/RSSI/postprocess helpers, DFS and spectral processing, dynamic ACK, antenna combining, channel-context events, power-save flags, and TX/RX debug/stat macros.

## Integration Points

- `init.c` calls `ath_rx_init()` and `ath_rx_cleanup()`.
- `main.c` calls `ath_startrecv()`, `ath_stoprecv()`, `ath_calcrxfilter()`, and `ath_rx_tasklet()` from reset/start/config/interrupt paths.
- `mac.c` provides descriptor parsing, RX abort, DMA stop, RXDP, and PCU receive control.
- `link.c` consumes `rx_active_count` updated after RX interrupts.
- mac80211 receives completed frames through `ieee80211_rx()` and airtime reporting through `ieee80211_sta_register_airtime()`.

## Risks

- DMA ownership transitions are delicate: sync, unmap, replacement allocation, and relink ordering must preserve both CPU access safety and hardware buffer availability.
- Legacy descriptor corruption workarounds intentionally discard paired buffers; regressions can leak corrupt frames or drop valid ones.
- Fragment handling stores state in `sc->rx.frag`; errors must free partial frames and avoid stale fragments.
- RX filter logic combines opmode, multiple vifs, channel context scanning, DFS, monitor mode, and chip-specific bits, so small changes can cause missing beacons, excessive promiscuous traffic, or broken radar/spectral handling.
- Power-save state changes depend on beacon parsing and multicast/moredata semantics; mistakes can strand the device awake or asleep.

## Test and Build Signals

Build coverage should include legacy DMA and EDMA chips, DFS/spectral options, BTCOEX, dynamic ACK, and channel-context paths. Runtime signals include RX buffer allocation success, stable receive throughput, no DMA mapping errors, correct beacon/PS behavior, no RX DMA stop failures, valid DFS/spectral events, AMPDU delivery with correct flags, airtime accounting, and absence of RX length/corrupt descriptor/rate warning floods.
