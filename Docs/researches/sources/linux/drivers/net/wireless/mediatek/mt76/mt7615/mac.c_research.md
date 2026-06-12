# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/mac.c

## Purpose
This file implements the mt7615-family MAC data path and MAC maintenance logic. It parses RX descriptors, builds TX wireless information descriptors, handles TX status/free notifications, updates airtime and MIB statistics, manages WTBL key/rate state, controls smart carrier sense and noise-floor tracking, handles runtime PM work, runs periodic MAC work, configures DFS radar detection, applies beacon filtering, and emits firmware coredumps.

## Important APIs/Data Structures
Public APIs include `mt7615_mac_reset_counters()`, `mt7615_mac_set_timing()`, `mt7615_mac_write_txwi()`, `mt7615_mac_wtbl_update()`, `mt7615_mac_sta_poll()`, `mt7615_mac_get_sta_tid_sn()`, `mt7615_mac_set_rates()`, `__mt7615_mac_wtbl_set_key()`, `mt7615_mac_wtbl_set_key()`, `mt7615_rx_check()`, `mt7615_queue_rx_skb()`, `mt7615_mac_set_scs()`, `mt7615_mac_enable_nf()`, `mt7615_mac_cca_stats_reset()`, `mt7615_update_channel()`, `mt7615_pm_wake_work()`, `mt7615_pm_power_save_work()`, `mt7615_mac_work()`, `mt7615_tx_token_put()`, `mt7615_dfs_init_radar_detector()`, `mt7615_mac_set_beacon_filter()`, and `mt7615_coredump_work()`.

Important static data includes ETSI, FCC, and Japan DFS radar specifications. Descriptor handling relies on fields from `mac.h`: RXD, RXV, TXD, TXS, TX-free token, and rate encoding masks.

## Control Flow
RX flow enters `mt7615_queue_rx_skb()` from mt76 DMA. It classifies descriptor packet type, dispatches TX status/free notifications to local handlers, sends MCU events to `mt7615_mcu_rx_event()`, or parses normal frames through `mt7615_mac_fill_rx()` before handing them to `mt76_rx()`. `mt7615_mac_fill_rx()` decodes WCID, checksum state, error flags, decryption flags, optional descriptor groups, RX vectors, timestamps, AMPDU metadata, channel/PHY selection, and header translation reversal.

TX flow uses `mt7615_mac_write_txwi()` to fill hardware TX descriptors with queue, port, WCID, frame type/subtype, key/protection, BA, fixed-rate, TX status PID, sequence, no-ack, and USB/MMIO-specific fields. TX status notifications are converted back into mac80211 status rates by `mt7615_fill_txs()` and `mt7615_mac_add_txs()`. TX-free notifications release mt76 tokens and complete SKBs.

Periodic MAC work updates survey/MIB statistics, checks SCS sensitivity periodically, checks TX status, and reschedules itself according to PM state. Runtime PM wake/power-save work transfers control between driver and firmware and reschedules queues/NAPI. DFS flow loads region-specific radar thresholds into firmware, starts or stops RDD chains, handles CAC state transitions, and supports 160/80+80 cases.

## Dependencies
The file depends on devcoredump, ethernet helpers, timekeeping, local `mt7615.h`, `mac.h`, `mcu.h`, trace headers, shared mt76 DMA helpers, mac80211 status APIs, Connac PM and MCU helpers, and many hardware registers. It assumes `struct mt7615_dev`, `struct mt7615_phy`, `struct mt7615_sta`, and `struct mt7615_vif` layouts from the main driver header.

## Integration Points
DMA RX calls `mt7615_queue_rx_skb()` and RX pre-checks can call `mt7615_rx_check()`. mac80211 station/key/rate paths call WTBL and rate functions from `main.c`. MCU code calls `mt7615_mac_write_txwi()` for beacon offload templates. PM work is scheduled by DMA and TX paths when the device is asleep. DFS and beacon-filter APIs are invoked from channel and BSS state changes.

## Risks
Descriptor parsing is length-sensitive; optional RXD groups must not advance past skb bounds. Header translation reversal and CCMP header insertion affect packet correctness and security metadata. TX status reconstruction depends on a time-based rate-set selection and can misreport rates if rate table updates race. Token-free handling differs for MT7615 and non-MT7615 token widths. DFS state machines must align with regulatory state or radar handling can be incorrect. PM work must avoid register access while the device is firmware-controlled.

## Test/Build Signals
Build signals include successful compilation of descriptor masks and exported symbols. Runtime signals include RX frames reaching mac80211 with correct RSSI/rate/channel/decrypt flags, TX status and rate control feedback working, no token leaks on TX-free events, stable periodic MAC work, correct survey/MIB counters, successful DFS CAC/radar transitions, working beacon filtering under firmware offload, and usable coredumps after firmware assert events.
