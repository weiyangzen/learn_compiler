# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/mac.c

## Purpose

`mac.c` implements the MT7996 low-level MAC data path and maintenance logic. It parses RX descriptors, builds TX descriptors, handles TX status/free notifications, manages hardware reorder offload pages and sessions, maintains MAC/MIB statistics, runs watchdog work, performs SER/full reset recovery, controls DFS radar detector state, and handles TWT agreement setup/teardown.

## Important APIs/data structures

- WTBL helpers: `mt7996_mac_wtbl_update()` and `mt7996_mac_wtbl_lmac_addr()` update and address firmware/hardware station table entries.
- RX path: `mt7996_rx_check()`, `mt7996_queue_rx_skb()`, `mt7996_mac_fill_rx()`, `mt7996_mac_fill_rx_rate()`, and `mt7996_reverse_frag0_hdr_trans()` classify packets, parse RXD groups, build `struct mt76_rx_status`, validate security/fragmentation, and pass accepted frames into mt76.
- TX path: `mt7996_mac_write_txwi()`, the 802.3/802.11 TXWI helpers, `mt7996_tx_prepare_skb()`, `mt7996_wed_init_buf()`, `mt7996_mac_tx_free()`, `mt7996_mac_add_txs()`, and `mt7996_tx_token_put()` manage TX descriptor layout, token allocation/freeing, DMA TXP metadata, status reporting, and queue wakeups.
- RRO path: `mt7996_rro_msdu_page_add()`, `mt7996_rro_rx_process()`, `mt7996_rro_msdu_page_map_free()`, page cache helpers, address-element lookup, and RX token cleanup manage hardware RX reorder page references.
- Maintenance: `mt7996_mac_reset_counters()`, `mt7996_mac_update_stats()`, `mt7996_update_channel()`, `mt7996_mac_sta_poll()`, and `mt7996_mac_work()` update survey, noise, airtime, ACK signal, MIB, and station rate data.
- Recovery: `mt7996_reset()`, `mt7996_mac_reset_work()`, `mt7996_mac_dump_work()`, `mt7996_mac_restart()`, and `mt7996_mac_full_reset()` coordinate MCU crash dumps, SER recovery, DMA reset, NAPI/worker stopping, token reinitialization, firmware reload, and mac80211 restart.
- DFS/TWT: `mt7996_dfs_init_radar_detector()` drives RDD state transitions; `mt7996_mac_add_twt_setup()` and `mt7996_mac_twt_teardown_flow()` validate, schedule, install, and delete TWT flows.

## Control flow

RX begins when mt76 calls `mt7996_queue_rx_skb()` or `mt7996_rx_check()`. Non-normal packets are dispatched as TX free notifications, MCU events, TX status blocks, or firmware monitor frames. Normal frames enter `mt7996_mac_fill_rx()`, which validates the band, running state, descriptor error bits, checksum flags, security state, RXD group boundaries, rate/vector metadata, A-MSDU flags, and fragmentation constraints. It then removes descriptor padding, reverses header translation for fragmented mesh frames when needed, marks 802.3 decap frames, decodes HE/EHT radiotap data, and supplies aggregation sequence metadata before handing the skb to `mt76_rx()`.

TX begins in `mt7996_tx_prepare_skb()`. It validates skb length, resolves the effective MLO link/WCID, consumes a token, rewrites EAPOL MLO addresses in software when hardware translation is unsuitable, adds TX status tracking, writes a TXWI when host TXD is needed, emits special MAC TXP metadata for AddBA requests, fills common firmware TXP buffers, marks management/cipher flags, and converts the DMA buffer list into the compact command format expected by hardware/firmware.

TX completion is driven by TX free and TXS RX packet types. `mt7996_mac_tx_free()` parses WCID-pair and MSDU-id records, refreshes station poll lists, updates retry/failure counters, releases tokens, completes skbs, and schedules the TX worker if tokens unblock. `mt7996_mac_add_txs_skb()` decodes rate/status information and updates per-WCID rate, MCS, NSS, bandwidth, and mode counters before completing mac80211 TX status.

RRO processing maps DMA addresses to cached `mt7996_msdu_page` objects. `mt7996_rro_rx_process()` walks indicated sequence windows, validates address-element signatures, obtains pages and RX tokens, syncs DMA buffers, builds skbs, handles multi-page or incomplete buffers through `q->rx_head`, forwards complete frames through the normal RX classifier, updates ACK sequence registers, and returns pages to the cache.

Watchdog work periodically updates surveys, every fifth pass reads MIB counters and all-station TX/RX info, checks beacon monitor state, checks TX status timeout, and requeues itself. Station polling reads per-WTBL airtime counters and ACK RSSI, clears counters near overflow, and feeds mac80211 airtime accounting.

Recovery has two tiers. SER/L1 recovery stops queues, WED/NPU, NAPI, workers, ROC, and MAC work, coordinates DMA stop/init/reset events with MCU state bits, resets DMA/tokens, restarts DMA/WED/NPU, reenables NAPI/workers/queues, updates beacons, and resumes watchdogs. Firmware watchdog/crash recovery queues coredump work, collects memory regions, then performs a full restart path that reloads firmware, reinitializes MAC/eeprom/TXBF/PHY runtime, clears stale vif/sta link state, resets mt76, and calls `ieee80211_restart_hw()`.

DFS control compares current mt76 DFS state with previous state, starts CAC and RDD for radar channels, transitions to active after CAC end, or stops/restarts normal RDD mode when DFS is disabled. TWT setup validates individual implicit 256-us-unit agreements, enforces duration limits, allocates flow/table IDs, schedules non-overlapping flows, sends MCU add/delete commands, and updates driver bitmasks under the mt76 mutex.

## Dependencies

- mt76 core TX/RX queue, token, WCID, NAPI, worker, survey, TX status, RX aggregation, and page-pool helpers.
- mac80211/cfg80211 frame parsing, station/vif/link, rate-info, TWT, DFS, radiotap, and airtime APIs.
- MT7996 firmware command helpers from `mcu.h` for station info, RDD, TWT, EEPROM, TXBF, RRO, channel MIB, and recovery events.
- Hardware register definitions and descriptor bitfields from local MT7996/connac headers.
- WED/NPU acceleration helpers for PPE checks, hardware RRO, TX/RX address updates, and queue filtering.
- Coredump helpers for firmware memory layout and crash submission.

## Integration points

- Called by mt76 driver hooks for TX preparation, RX skb processing, RX packet precheck, WED buffer initialization, RRO page addition, RRO indication handling, TX token cleanup, and periodic MAC work.
- Called by `main.c` for channel changes, beacon updates, WTBL updates, station link removal, TWT operations, DFS initialization, coverage class, and PHY run setup.
- Called by `init.c` during MAC initialization, TXBF initialization, reset work setup, deferred init, unregister token cleanup, and RRO page-map cleanup.
- Reports rates, TX status, airtime, RX status, ACK signal, station statistics, survey noise, and MIB counters back into mt76/mac80211.
- Coordinates reset with MCU interrupt handlers through `dev->recovery.state`, `dev->reset_wait`, and queued work on `dev->mt76.wq`.

## Risks

- Descriptor parsing is length-sensitive; every RXD group advances the pointer and must reject malformed or truncated skbs before dereferencing.
- MLO link selection appears in TX, RX WCID resolution, TX status, and station polling. Inconsistent link IDs can charge stats to the wrong link or transmit through the wrong WCID.
- `mt7996_tx_prepare_skb()` dereferences `sta` in the MLO data path when QoS/802.3 conditions match; callers must only reach that branch with a station-backed skb.
- Token ownership is central to TX completion and reset. Missed token release can stall TX; double release can corrupt status completion.
- RRO page tracking uses DMA-address hashing and page caches under spin locks. Lost page-map entries or stale signatures can leak buffers or drop reordered frames.
- Reset paths mix NAPI disable/enable, workers, WED/NPU state, MCU events, IRQ masks, and firmware reload. Ordering regressions can deadlock recovery or resume traffic before descriptors are valid.
- TWT scheduling is local list-based placement; changes to interval/duration math can create overlapping firmware agreements.

## Test/build signals

- Build coverage should include WED, NPU, 64-bit DMA addresses, mesh, and debugfs/coredump configurations because code paths change materially.
- RX tests should cover normal 802.11, hardware 802.3 decap, encrypted frames, A-MSDU, mesh A4, fragmented unicast, invalid multicast fragments, HE/EHT radiotap, checksum offload, TXS, TX free, MCU events, and firmware monitor packets.
- TX tests should cover management, beacon, multicast, EAPOL MLO, AddBA, 802.3 encap offload, fixed-rate frames, no-ack frames, offchannel WCIDs, and token exhaustion/recovery.
- Reset validation should exercise MCU STOP_DMA recovery and WDT/full coredump recovery, confirming queues wake, beacons return, tokens are reinitialized, and watchdog work resumes.
- RRO validation should stress reorder windows, page rollover, missing tokens, invalid signatures, WED/NPU modes, and cleanup on unregister.
- DFS/TWT signals include successful CAC/RDD transitions on radar channels and accepted/rejected TWT setup responses with firmware agreement add/delete commands.
