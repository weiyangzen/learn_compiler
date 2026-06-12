# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/mac.c

## Purpose
This file implements core MT7915 MAC data-path and maintenance behavior: RX parsing, TX descriptor preparation, TX-free/TX-status handling, per-station polling, channel/stat updates, timing, noise floor, reset/recovery, DFS radar detector setup, and TWT flow management.

## Important APIs/data structures
- DFS radar spec constants define ETSI, FCC, and Japan pulse/pattern tables consumed by MCU radar configuration.
- `mt7915_mac_wtbl_update()` and `mt7915_mac_wtbl_lmac_addr()` manipulate WTBL state.
- `mt7915_mac_fill_rx()` parses normal RX descriptors into `struct mt76_rx_status`.
- `mt7915_mac_write_txwi()` and `mt7915_tx_prepare_skb()` build TXWI and firmware TXP descriptors with mt76 tokens/status IDs.
- `mt7915_rx_check()` and `mt7915_queue_rx_skb()` dispatch RX packet types.
- `mt7915_mac_reset_work()`, `mt7915_mac_dump_work()`, and `mt7915_reset()` drive recovery and coredump submission.
- `mt7915_dfs_init_radar_detector()` configures radar detection.
- `mt7915_mac_add_twt_setup()` and `mt7915_mac_twt_teardown_flow()` manage target wake time flows.

## Control flow
TX preparation validates frame length, selects a WCID, periodically requests TX status, consumes a token, writes TXWI, fills the firmware TXP buffer array, marks cipher/management/BSS fields, stores token/WDS WCID, and rewrites the DMA buffer layout for firmware parsing. RX dispatch examines packet type: tx-free notifications release tokens and update retry/failure stats, events go to MCU, RX vectors update testmode measurements, TX status blocks update mt76 status, firmware monitor packets go to debugfs relay, and normal packets are parsed and passed to `mt76_rx()`. Maintenance work polls stations, updates MIB/channel/noise stats, checks severe conditions, and schedules itself. Reset work disables interrupts/NAPI/workers, resets tokens/DMA/MCU state, restores beacons, and coordinates recovery state.

## Dependencies
It includes Linux etherdevice/timekeeping, `coredump.h`, `mt7915.h`, `../dma.h`, `mac.h`, and `mcu.h`. It depends on mt76 connac2 TXWI/TXS helpers, mt76 queue/token/status APIs, mac80211 station/interface iteration, MCU commands, debugfs logging hooks, DMA reset, coredump APIs, and chip-specific register definitions.

## Integration points
`dma.c` queues deliver RX packets to `mt7915_queue_rx_skb()` and use `mt7915_tx_prepare_skb()` through driver ops. `init.c` schedules `mt7915_mac_work`, `mt7915_mac_sta_rc_work`, reset, and dump work, and calls `mt7915_mac_init()`. `debugfs.c` consumes stats and firmware logs from this file. `main.c` and MCU code call DFS/TWT/channel/timing helpers through mac80211 operations.

## Risks
RX descriptor parsing must account for band index, header translation, checksum flags, AMSDU errors, encryption/MIC errors, radiotap fields, and WCID lookup; a small bitfield error can corrupt packets or station accounting. TX token release paths differ between old and v3 tx-free formats and WED/non-WED operation. Reset/recovery ordering is complex and can race with NAPI, workers, MCU waits, and coredump capture. DFS region and radar-detector setup must match regulatory requirements.

## Test/build signals
Build should cover testmode and non-testmode, WED/non-WED, coredump enabled/disabled, and supported chip variants. Runtime signals include clean RX/TX under traffic, accurate TX status/retry counters, no token leaks, stable reset recovery after firmware crash, correct DFS CAC/radar behavior, working TWT setup/teardown, and updated survey/noise/MIB stats.
