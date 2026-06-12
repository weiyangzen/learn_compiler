# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/mac.c

## Purpose
This file implements MT7603 MAC runtime behavior: WTBL station table programming, timing, RX descriptor parsing, TXWI generation, key installation, rate table updates, TX status handling, DMA/MAC start-stop, watchdog reset recovery, airtime/survey accounting, EDCCA, and dynamic sensitivity tuning.

## Important APIs/Data Structures
- WTBL helpers include `mt7603_wtbl_init()`, `mt7603_wtbl_clear()`, `mt7603_wtbl_update_cap()`, `mt7603_wtbl_set_rates()`, `mt7603_wtbl_set_key()`, `mt7603_wtbl_set_ps()`, and `mt7603_filter_tx()`.
- RX/TX data path functions include `mt7603_mac_fill_rx()`, `mt7603_tx_prepare_skb()`, `mt7603_mac_add_txs()`, and `mt7603_tx_complete_skb()`.
- MAC control functions include `mt7603_mac_set_timing()`, `mt7603_mac_dma_start()`, `mt7603_mac_start()`, `mt7603_mac_stop()`, and `mt7603_pse_client_reset()`.
- Maintenance functions include `mt7603_mac_sta_poll()`, `mt7603_update_channel()`, `mt7603_cca_stats_reset()`, and `mt7603_mac_work()`.

## Control Flow
Station/interface setup initializes WTBL entries and rate/key state. TX preparation assigns a packet ID for status, handles PS/probe-rate state, and writes an eight-word TX descriptor. RX descriptor parsing validates packet groups, fills `mt76_rx_status`, handles decrypted PN/CCMP metadata, extracts rate/RSSI/timestamp data, and strips descriptor padding before common RX delivery. Periodic MAC work updates survey/aggregation stats, checks EDCCA and false CCA sensitivity, evaluates watchdog counters, and performs a full DMA/MAC reset if queues, RX, beacons, PSE, or MCU appear stuck.

## Dependencies
The file depends on MT7603 register and descriptor definitions, common mt76 TX status, RX reorder, airtime, queue, and polling helpers, mac80211 rate/key/aggregation APIs, timekeeping, tasklet/NAPI coordination, and tracepoints.

## Integration Points
`main.c` calls station, AMPDU, rate, key, start/stop, and timing functions through mac80211 operations. `dma.c` calls RX fill and TX status parsers. `init.c` calls MAC initialization/start functions. `debugfs.c` exposes counters maintained here.

## Risks
This is the most concurrency-sensitive MT7603 file. WTBL updates require TX stopping and hardware busy polling. Descriptor parsing must reject malformed lengths to avoid invalid SKB access. Watchdog reset disables queues, tasklets, and NAPI and must restore IRQ masks and beacon timers correctly. Key and PN handling affects security.

## Test/Build Signals
Runtime signals include successful association, encrypted traffic, AMPDU setup/teardown, accurate TX status and rate control feedback, RX RSSI/rate reporting, airtime counters, no repeated watchdog resets, EDCCA behavior in ETSI domains, and recovery from forced `reset_test` causes.
