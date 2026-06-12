# Research: sources/linux/drivers/net/wireless/ath/ath9k/debug.c

## Purpose
`debug.c` implements ath9k debugfs, statistic accounting, register inspection/mutation, reset controls, ANI/TPC/NF toggles, DMA/interrupt/queue dumps, antenna diversity reporting, BT/WOW/dynack hooks, and ethtool statistics.

## Important APIs/Data Structures
- Public APIs include `ath9k_debug_sync_cause()`, `ath9k_debug_stat_ant()`, `ath_debug_stat_interrupt()`, `ath_debug_stat_tx()`, `ath_debug_stat_rx()`, `ath9k_get_et_strings()`, `ath9k_get_et_sset_count()`, `ath9k_get_et_stats()`, `ath9k_deinit_debug()`, and `ath9k_init_debug()`.
- Uses `struct ath9k_debug`, `struct ath_stats`, interrupt/TX/RX/antenna/reset stats from `debug.h`, and `struct ath_rx_stats` from common debug.
- Debugfs files include `debug`, `ani`, `dma`, `interrupt`, `xmit`, `queues`, `misc`, `reset`, `recv`, `phy_err`, `rx_chainmask`, `tx_chainmask`, `paprd`, `regidx`, `regval`, `regdump`, `dump_nfcal`, EEPROM dumps, GPIO values, antenna diversity, BT/WOW/dynack optional files, `tpc`, and `nf_override`.

## Control Flow
- Initialization creates the `ath9k` debugfs directory and registers core, common, DFS, spectral, TX99, and optional files.
- Stat functions increment interrupt, sync-cause, TX, RX, and antenna counters from runtime paths.
- Read handlers format current state using seq_file or temporary buffers; write handlers parse userspace input for debug mask, ANI enable, BT antenna diversity, reset, register write, WOW, TPC, and NF override.
- Register dump allocates a vmalloc buffer and skips known register holes.
- Ettool methods export stable stat names and fill u64 data from debug counters.
- Deinit currently closes common spectral debug resources.

## Dependencies
- Depends on `ath9k.h`, debugfs, seq_file, vmalloc, unaligned helpers, hardware register read/write ops, common debug/spectral/DFS helpers, and feature configs such as `CONFIG_ATH_DEBUG`, `CONFIG_ATH9K_BTCOEX_SUPPORT`, `CONFIG_ATH9K_WOW`, and `CONFIG_ATH9K_DYNACK`.

## Integration Points
- Runtime hot paths call stat helpers from interrupt, TX, RX, antenna, reset, and sync-cause handling.
- Debugfs writes can trigger hardware reset, hardware register writes, ANI changes, TX power recalculation, and NF loading.
- Ettool consumers receive a subset of debug counters.
- Delegates common debugfs setup to common/DFS/spectral helpers.

## Risks
- Register read/write and NF override debugfs files are powerful and can destabilize hardware.
- Some counters are unsynchronized and diagnostic-only.
- Fixed-size formatted buffers can truncate output.
- Reset write path must avoid queuing resets while device invalid/shutdown.
- Optional config sections create different debugfs ABI surfaces.

## Test/Build Signals
- Build matrix should include debugfs enabled/disabled and optional BT/WOW/DYNACK/ATH_DEBUG combinations.
- Runtime signals include debugfs file presence, readable counters, successful reset request behavior, ethtool stats count matching `ATH9K_SSTATS_LEN`, and no WARN from ethtool stat fill.
