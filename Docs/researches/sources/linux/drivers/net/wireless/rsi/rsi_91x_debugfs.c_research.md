# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_debugfs.c

## Purpose
This file creates RSI debugfs files for firmware version, driver TX state/statistics, debug-zone control, and SDIO statistics.

## Important APIs/Data Structures
Public APIs are `rsi_init_dbgfs()` and `rsi_remove_dbgfs()`. File operations are generated through `FOPS()` and `FOPS_RW()` macros. The debugfs file table `dev_debugfs_files[]` defines `version`, `stats`, `debug_zone`, and `sdio_stats`. Output data comes from `struct rsi_common`, `struct rsi_hw`, `struct rsi_91x_sdiodev`, and global `rsi_zone_enabled`.

## Control Flow
Initialization allocates `struct rsi_debugfs`, creates a directory named after the wiphy, and creates the configured number of files from `dev_debugfs_files[]`. Reads use `single_open()` plus seq_file callbacks. `version` prints LMAC version fields, `stats` prints FSM state and TX queue counters, `debug_zone` reads or writes the enabled debug mask, and `sdio_stats` prints SDIO interrupt/buffer counters. Removal recursively deletes the directory.

## Dependencies
The file depends on debugfs, seq_file, RSI debugfs definitions, common driver state, and SDIO private structures. The unconditional inclusion of `rsi_sdio.h` reflects that `sdio_stats` expects SDIO device state when that file is exposed.

## Integration Points
`CONFIG_RSI_DEBUGFS` includes this object through the Makefile. Driver initialization calls `rsi_init_dbgfs()` after mac80211/wiphy state is available. Removal calls `rsi_remove_dbgfs()`.

## Risks
`rsi_init_dbgfs()` uses `adapter->num_debugfs_entries` to index into `dev_debugfs_files[]`; that count must not exceed the table size and should match bus capabilities. `sdio_stats_read()` assumes `adapter->rsi_dev` is an SDIO device; exposing it for non-SDIO adapters would be unsafe. `debug_zone` is writable by mode `0666`, allowing runtime debug verbosity changes by any writer with filesystem access.

## Test/Build Signals
Build signals include debugfs/seq_file APIs and RSI SDIO/common structures resolving. Runtime signals include files appearing under the wiphy-named debugfs directory, readable version/stats output, writable `debug_zone`, and recursive cleanup on removal.
