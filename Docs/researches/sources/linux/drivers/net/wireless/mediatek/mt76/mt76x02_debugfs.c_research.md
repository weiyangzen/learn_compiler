# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_debugfs.c

## Purpose
Debugfs instrumentation for shared mt76x02 runtime state. It exposes queue state, temperature, transmit power, rate power tables, AGC state, DFS detector counters, EDCCA control, AMPDU statistics, and watchdog reset count.

## Important APIs/Data Structures
Important APIs are `mt76x02_init_debugfs`, seqfile show handlers for AMPDU/DFS/rate power/AGC/TX power, and `fops_edcca` with get/set callbacks. Data read from `struct mt76x02_dev` includes `cal`, `dfs_pd`, `rate_power`, `target_power_delta`, and `tx_hang_reset`.

## Control Flow
Initialization calls `mt76_register_debugfs`, then creates seqfiles and scalar debugfs entries. EDCCA writes take the mt76 mutex, update monitor flags, and reinitialize EDCCA based on the current DFS region.

## Dependencies
Depends on Linux debugfs/seq_file helpers, mt76 debugfs helpers, shared DFS structures, and shared EDCCA initialization in `mt76x02_mac.c`.

## Integration Points
Registered by mt76x2 PCI device registration and usable by developers/operators to inspect DFS, calibration, queues, and power behavior. EDCCA debugfs writes directly influence MAC/PHY register state.

## Risks
Debugfs is diagnostic but mutable entries like `tpc` and `edcca` can alter live behavior. Handlers assume device-private data remains valid under debugfs lifetime management and that DFS structures are initialized on MMIO devices.

## Test/Build Signals
Build requires `CONFIG_DEBUG_FS` support through kernel debugfs APIs and mt76 helpers. Runtime signals are the presence and readability of debugfs files, sensible counter updates during traffic/radar events, and successful EDCCA toggling.
