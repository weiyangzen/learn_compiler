# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/debugfs.c

## Purpose
This file adds MT7603-specific debugfs entries for aggregation counters, queue state, EDCCA control, reset cause counters, radio sensitivity state, and dynamic sensitivity tuning.

## Important APIs/Data Structures
- `mt7603_init_debugfs()` creates all debugfs files under the mt76 device debugfs directory.
- `mt7603_ampdu_stat_show()` formats aggregation bucket counters from `dev->mphy.aggr_stats`.
- `mt7603_edcca_set()` and `mt7603_edcca_get()` expose EDCCA monitor enable state.
- `mt7603_reset_read()` exposes `dev->reset_cause[]`.
- `mt7603_radio_read()` exposes sensitivity and false CCA state.

## Control Flow
After device registration, `mt7603_init_debugfs()` calls `mt76_register_debugfs()` and creates files. Reads snapshot driver state through seq_file callbacks. Writes to `edcca` take `dev->mt76.mutex`, update region-gated ED monitor state, and reinitialize EDCCA settings.

## Dependencies
The file depends on debugfs, seq_file helpers, common mt76 queue debug output, MT7603 EDCCA initialization from `main.c`, and reset/sensitivity fields in `struct mt7603_dev`.

## Integration Points
`init.c` calls this after `mt76_register_device()`. `mac.c` updates aggregation, reset, false CCA, and sensitivity fields that these files expose. The EDCCA control affects register programming through `mt7603_init_edcca()`.

## Risks
Debugfs writes change live radio behavior and must hold the mutex. Values are diagnostic and can be read while counters change. The reset cause strings must stay aligned with `enum mt7603_reset_cause`.

## Test/Build Signals
Build signals include debugfs APIs available in the kernel configuration. Runtime signals include the presence of `ampdu_stat`, `xmit-queues`, `edcca`, `reset_test`, `reset`, `radio`, `sensitivity_limit`, and `dynamic_sensitivity` files with sensible content.
