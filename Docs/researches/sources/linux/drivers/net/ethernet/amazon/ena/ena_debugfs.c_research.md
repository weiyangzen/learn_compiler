# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_debugfs.c

## Purpose

This file implements optional debugfs support for ENA, currently exposing PHC internal statistics under a per-device debugfs directory.

## Important APIs/Data Structures

- `phc_stats_show()` emits PHC counters from `adapter->ena_dev->phc.stats` when PHC is active.
- `DEFINE_SHOW_ATTRIBUTE(phc_stats)` creates the file operations for the seq_file show function.
- `ena_debugfs_init()` creates a debugfs directory named after the PCI device and adds a read-only `phc_stats` file.
- `ena_debugfs_terminate()` recursively removes the debugfs directory.

## Control Flow

All code is compiled only under `CONFIG_DEBUG_FS`. Init obtains `struct ena_adapter` from the netdev private area, creates the directory, then creates the stats file. Reads of `phc_stats` call `phc_stats_show()`, which exits quietly if PHC is inactive and otherwise prints five counters. Termination removes all entries below `adapter->debugfs_base`.

## Dependencies

The file depends on debugfs, seq_file, PCI, `ena_debugfs.h`, and `ena_phc.h`. It reads PHC state stored in `struct ena_com_dev` via the adapter.

## Integration Points

The netdev lifecycle is expected to call `ena_debugfs_init()` after adapter setup and `ena_debugfs_terminate()` during teardown. PHC active-state policy comes from `ena_phc_is_active()`, and the counters are updated by PHC communication code in `ena_com.c`.

## Risks

`debugfs_create_dir()` and `debugfs_create_file()` return values are not checked. If creation fails, later recursive removal should still be safe but the missing diagnostics can make debugfs setup failures quiet. Counter reads are not locked, so values are best-effort snapshots.

## Test/Build Signals

With `CONFIG_DEBUG_FS=y`, the driver should create a per-device debugfs directory containing `phc_stats`; reading it should show PHC counters only when PHC is active. With debugfs disabled, this file contributes no compiled code and callers use inline stubs from the header.
