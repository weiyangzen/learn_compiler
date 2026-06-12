# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_dfs.c

## Purpose
Dynamic Frequency Selection radar detection for mt76x02 MMIO devices. It programs region/channel-width radar thresholds, combines hardware pulse detection with a software sequence detector, responds to regulatory changes, and reports radar to mac80211.

## Important APIs/Data Structures
Key data includes region-specific `mt76x02_radar_specs` arrays, event ring buffers, sequence lists, hardware pulse records, stats, and `struct mt76x02_dfs_pattern_detector`. Important functions are `mt76x02_dfs_init_detector`, `mt76x02_dfs_init_params`, `mt76x02_phy_dfs_adjust_agc`, the DFS tasklet, and `mt76x02_regd_notifier`.

## Control Flow
Regulatory notifier changes DFS domain under the mt76 mutex, toggles EDCCA for ETSI, initializes parameters, and enables/disables the GP timer interrupt. The tasklet periodically fetches debug-mode pulse events into ring buffers, extends/creates PRI sequences, reports software detections, then checks hardware engines for valid pulses and reports radar detections.

## Dependencies
Depends on cfg80211/mac80211 DFS regions and radar reporting, mt76 timer/IRQ helpers, BBP DFS/AGC registers, shared device calibration state, tasklets, lists, jiffies timing, and EDCCA helpers.

## Integration Points
Initialized from shared device setup for non-USB devices and invoked from the MMIO interrupt handler on `MT_INT_GPTIMER`. Channel changes call DFS init, and debugfs exposes detector counters.

## Risks
False positives/negatives are sensitive to regional tables, AGC adjustment, timestamp wrap handling, event-ring pruning, and chirp heuristics. The code allocates sequence nodes with `GFP_ATOMIC`; memory pressure could weaken software detection. Incorrect DFS region handling has regulatory impact.

## Test/Build Signals
Build depends on non-USB mt76x02 support and DFS-capable mac80211/cfg80211 APIs. Runtime validation requires radar/CAC scenarios, debugfs `dfs_stats`, GP timer IRQ activity, and `ieee80211_radar_detected` behavior on radar channels.
