# Research: sources/linux/drivers/net/wireless/ath/dfs_pri_detector.h

## Purpose
`dfs_pri_detector.h` declares the PRI detector interface and candidate sequence state used by the ath DFS pattern detector.

## Important APIs and Data Structures
The header declares external `global_dfs_pool_stats`, `struct pri_sequence`, `struct pri_detector`, and `pri_detector_init()`. `struct pri_detector` exposes function pointers for `exit`, `add_pulse`, and `reset`, plus the radar spec pointer and private queue/window state.

## Control Flow
There is no direct code flow. The header defines the lifecycle contract: create with `pri_detector_init()`, feed pulses through `add_pulse`, clear with `reset`, and destroy with `exit`.

## Dependencies
It includes Linux list support and relies on types from `dfs_pattern_detector.h`, such as `struct ath_dfs_pool_stats`, `struct radar_detector_specs`, and `struct pulse_event`, being visible to consumers.

## Integration Points
`dfs_pri_detector.c` implements the interface; `dfs_pattern_detector.c` allocates and drives instances. The structures are part of the internal ath DFS stack rather than a general kernel API.

## Risks
The header exposes fields marked private, so external code could bypass function pointers and violate invariants. The global pool stats declaration couples all detector instances to singleton pools.

## Test and Build Signals
Build signal is clean inclusion order with `dfs_pattern_detector.h`. Runtime signals are correct sequence detection and pool stat changes through callers.
