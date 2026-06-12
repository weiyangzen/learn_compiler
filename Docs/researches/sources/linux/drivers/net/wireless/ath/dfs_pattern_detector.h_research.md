# Research: sources/linux/drivers/net/wireless/ath/dfs_pattern_detector.h

## Purpose
`dfs_pattern_detector.h` declares the DFS pulse and radar-pattern interfaces shared by ath DFS detector implementations and callers.

## Important APIs and Data Structures
The header defines `PRI_TOLERANCE`, `struct ath_dfs_pool_stats`, `struct pulse_event`, `struct radar_detector_specs`, and `struct dfs_pattern_detector`. The public constructor is `dfs_pattern_detector_init(struct ath_common *common, enum nl80211_dfs_regions region)`.

## Control Flow
There is no direct runtime flow. The control abstraction is through function pointers in `struct dfs_pattern_detector`: `exit`, `set_dfs_domain`, `add_pulse`, and `get_stats`.

## Dependencies
It includes Linux types, list handling, and nl80211 DFS region definitions. It references `struct ath_common` without defining it, relying on consumers or companion headers for the full definition.

## Integration Points
`dfs_pattern_detector.c` implements this interface, and `dfs_pri_detector.c` consumes `struct pulse_event` and `struct radar_detector_specs`. Ath drivers use the interface to create a detector, select a regulatory DFS domain, and report pulses from hardware/firmware.

## Risks
The function-pointer API exposes mutable detector state; callers must honor lifetime and serialization expectations from the implementation. The radar spec comments include a typo describing `pri_max` as "minimum pri", so implementers must rely on field names and code behavior.

## Test and Build Signals
Build signals include clean inclusion from both detector C files and driver code. Tests should validate ABI expectations for pulse width, timestamp, frequency, chirp, and returned `radar_detector_specs` copying from `add_pulse()`.
