# Research: sources/linux/drivers/net/wireless/ti/wl12xx/debugfs.c

## Purpose
`debugfs.c` registers wl12xx firmware statistics counters under debugfs using wlcore's generic debugfs macros and the wl12xx-specific statistics layout.

## Important APIs/Data Structures
The main public API is `wl12xx_debugfs_add_files(struct wl1271 *wl, struct dentry *rootdir)`. The file uses `WL12XX_DEBUGFS_FWSTATS_FILE()` to define read handlers for fields in `struct wl12xx_acx_statistics`, then uses `DEBUGFS_FWSTATS_ADD()` to create files.

## Control Flow
At initialization, `wl12xx_debugfs_add_files()` creates a module directory under the wlcore root, creates `fw_stats`, then adds TX/RX/DMA/ISR/WEP/power/MIC/AES/event/PS/RX pipe statistic files. It returns zero after attempting file creation.

## Dependencies
It depends on `../wlcore/debugfs.h`, `../wlcore/wlcore.h`, local `wl12xx.h`, `acx.h`, and `debugfs.h`. Field names must match `struct wl12xx_acx_statistics`.

## Integration Points
`main.c` assigns `.debugfs_init = wl12xx_debugfs_add_files` in `wl12xx_ops`, and setup sets `wl->stats.fw_stats_len` to the wl12xx stats structure size.

## Risks
Debugfs creation errors are not surfaced strongly. If firmware statistics layout changes, files may read wrong offsets. Some statistics fields such as reserved arrays are intentionally skipped.

## Test/Build Signals
Build validates macro-generated functions and field references. Runtime validation is a populated debugfs tree with readable `fw_stats` entries after device registration and firmware stats retrieval.
