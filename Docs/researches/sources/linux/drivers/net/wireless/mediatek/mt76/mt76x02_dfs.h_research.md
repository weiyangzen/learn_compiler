# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_dfs.h

## Purpose
Header describing mt76x02 DFS detector constants, event/sequence data structures, and exported DFS entry points.

## Important APIs/Data Structures
Defines timing constants such as `MT_DFS_SW_TIMEOUT`, event/sequence windows, PRI margins, engine count, region limits, `struct mt76x02_radar_specs`, event ring buffers, sequences, hardware pulses, stats, and `struct mt76x02_dfs_pattern_detector`.

## Control Flow
No runtime flow exists in the header. It establishes the state layout consumed by the DFS tasklet and debugfs, plus prototypes for detector initialization, parameter programming, regulatory notification, and AGC adjustment.

## Dependencies
Depends on Linux types, `nl80211` DFS region values, list/tasklet types included through consumers, and `struct mt76x02_dev` forward use from the common header inclusion graph.

## Integration Points
Embedded as `dfs_pd` inside `struct mt76x02_dev`; used by `mt76x02_dfs.c`, `mt76x02_debugfs.c`, `mt76x02_mmio.c`, and shared initialization paths.

## Risks
Changing buffer lengths, thresholds, or structure fields changes radar detector behavior and debugfs ABI expectations. The timestamp macros assume the hardware DFS readout format.

## Test/Build Signals
Compile coverage comes from all non-USB mt76x02 builds. Runtime evidence is indirect through DFS init, radar detection, and debugfs stats.
