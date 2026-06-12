# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_core.c

## Purpose
This file implements the RSI core TX queuing and scheduling path. It classifies mac80211 SKBs, prepares management/data descriptors, queues packets by software/WMM priority, selects queues with a weighted contention algorithm, and sends packets to HAL/coex/bus layers.

## Important APIs/Data Structures
Public APIs are `rsi_core_qos_processor()`, `rsi_find_sta()`, `rsi_get_vif()`, and `rsi_core_xmit()`. Internal helpers operate on `struct rsi_common`, `struct wmm_qinfo`, per-priority `tx_queue[]`, `struct skb_info`, station table entries, and vif private data. Queue constants include EDCA queues, management queues, beacon queue, watermarks, and `INVALID_QUEUE`.

## Control Flow
`rsi_core_xmit()` validates device state, rejects TX during WoWLAN, copies key presence into driver data, identifies vif by source address, classifies management/control/qos/data frames, optionally notifies station connection on association requests, prepares descriptors, starts BA sessions for AP/GO unicast data, applies queue watermarks, enqueues the SKB, and wakes the TX thread. `rsi_core_qos_processor()` repeatedly selects a queue, checks hardware queue availability, wakes mac80211 queues below low watermark, dequeues one packet, and sends it as beacon, coex WLAN, management, or data. Queue choice favors beacon and management first, then weighted EDCA contention with TXOP-based burst counts for VO/VI.

## Dependencies
The file depends on mac80211 frame parsing, queue stop/wake APIs, duration calculation for TXOP accounting, RSI descriptor preparation in HAL, management/HAL send paths, coexistence hooks under `CONFIG_RSI_COEX`, station/vif state, and driver thread events.

## Integration Points
mac80211 TX enters through `rsi_core_xmit()`. The RSI TX thread calls `rsi_core_qos_processor()`. HAL functions prepare descriptors and send packets onward. Coexistence mode reroutes WLAN packets through `rsi_coex_send_pkt()`.

## Risks
The code depends on `IEEE80211_SKB_CB` union layout and immediately copies needed control fields into driver data. Queue watermarks must match mac80211 queue stop/wake behavior to avoid stalls or drops. Vif lookup by source MAC and station lookup by destination MAC can fail and drop packets. TXOP burst logic walks SKB queue links and assumes stable queue contents during scheduling.

## Test/Build Signals
Build signals include references to HAL descriptor preparation, coex conditionals, and mac80211 APIs. Runtime signals include TX thread wakeups, queue stop/wake behavior around watermarks, descriptor preparation success, BA session start requests, and increasing `tx_stats.total_tx_pkt_send[]`.
