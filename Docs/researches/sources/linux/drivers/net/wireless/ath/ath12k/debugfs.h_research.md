# Research: sources/linux/drivers/net/wireless/ath/ath12k/debugfs.h

## Purpose

`debugfs.h` declares ath12k debugfs integration and debugfs-only TPC statistics constants/enums. It also provides disabled-build stubs for configurations without `CONFIG_ATH12K_DEBUGFS`.

## Important APIs and Data Structures

When debugfs is enabled, the header declares SoC, pdev, per-radio, unregister, and per-vif debugfs helpers plus inline readers for extended RX stats state and RX filter value. It defines TPC table dimensions, rate counts for CCK/OFDM/HT/VHT/HE/EHT, NSS limits, invalid/max TPC values, output buffer size, and support-mode bit positions.

Enums `wmi_tpc_pream_bw`, `ath12k_debug_tpc_stats_ctl_mode`, and `ath12k_debug_tpc_stats_support_modes` describe preamble/bandwidth rows, CTL power table modes, and firmware capability bits used by `debugfs.c`.

## Control Flow

This header does not execute debugfs operations. It controls compile-time behavior: enabled builds use real functions from `debugfs.c`; disabled builds compile to no-op registration helpers, false extended RX stats state, and zero RX filter.

## Dependencies

The enabled declarations reference `struct ath12k_base`, `struct ath12k`, `struct ieee80211_hw`, and `struct ieee80211_vif`. The constants depend on kernel `GENMASK()` and `HZ` availability through including contexts.

## Integration Points

Core startup/teardown calls SoC and pdev debugfs helpers. MAC registration and vif add paths call per-radio and per-vif helpers. DP and monitor code can query `ath12k_debugfs_is_extd_rx_stats_enabled()` and `ath12k_debugfs_rx_filter()` regardless of build configuration.

## Risks

Debugfs-disabled stubs must remain semantically safe for callers that query RX filter state. TPC constants encode assumptions about firmware statistics array dimensions, EHT puncturing modes, NSS limits, and output buffer size; mismatches with firmware WMI layouts can produce bad stats output. `TPC_STATS_WAIT_TIME` is defined twice with the same value, which is harmless but indicates duplication.

## Test and Build Signals

Build both `CONFIG_ATH12K_DEBUGFS=y` and disabled variants. Runtime signals in enabled builds include creation of expected files, correct TPC mode/rate formatting, and RX filter state changes. Disabled builds should have no debugfs side effects while callers still compile and receive default false/zero values.
