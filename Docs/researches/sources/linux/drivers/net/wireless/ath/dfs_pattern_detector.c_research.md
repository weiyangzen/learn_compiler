# Research: sources/linux/drivers/net/wireless/ath/dfs_pattern_detector.c

## Purpose
`dfs_pattern_detector.c` implements the regulatory DFS radar pattern detector facade. It selects radar pattern tables for ETSI, FCC, and JP domains, creates per-channel detector sets, routes pulse events to PRI detectors, and reports radar detection to ath drivers.

## Important APIs and Data Structures
The exported API is `dfs_pattern_detector_init()`, returning a `struct dfs_pattern_detector` with function pointers `exit`, `set_dfs_domain`, `add_pulse`, and `get_stats`. Internal structures include `struct radar_types` and flexible-array `struct channel_detector`, which holds one `struct pri_detector *` per radar type for a given frequency.

## Control Flow
Initialization allocates a detector, installs default function pointers, initializes the channel-detector list, and sets the requested DFS domain. Domain changes clear all channel detector state and select the matching radar specification table. `dpd_add_pulse()` treats unset domains as fail-safe radar detection, gets or creates a per-frequency detector set, resets all detectors on timestamp wraparound, and feeds the pulse to each radar-type PRI detector until one reports a matching sequence.

## Dependencies
The file depends on `dfs_pattern_detector.h`, `dfs_pri_detector.h`, `ath.h`, Linux slab allocation, lists, exports, nl80211 DFS region enums, and `CONFIG_CFG80211_CERTIFICATION_ONUS` gating.

## Integration Points
Ath drivers initialize this detector when DFS/certification support is available and pass PHY radar pulse events into `add_pulse`. It delegates sequence matching to `dfs_pri_detector.c` and reports pool statistics from the global PRI detector pools.

## Risks
Regulatory pattern constants are safety-critical: wrong width, PRI, PPB, threshold, or chirp settings can create false positives or missed radar events. Dynamic allocation uses `GFP_ATOMIC`, so allocation failures can prevent channel detector creation. Unset-domain fail-safe detection is conservative but may affect operation if domain initialization fails. The source snapshot shows a duplicated `ath_dbg(dpd->common, DFS,` line in the allocation-failure path, a likely syntax/build risk.

## Test and Build Signals
Compile with `CONFIG_CFG80211_CERTIFICATION_ONUS` enabled and disabled. Functional tests should feed known ETSI/FCC/JP pulse sequences, nonmatching pulses, timestamp wraparound, multi-frequency pulses, and allocation-failure paths. `get_stats()` and ath DFS debug logs are useful runtime signals.
