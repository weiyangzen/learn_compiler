# Research: sources/linux/drivers/misc/sgi-gru/gruprocfs.c

## Purpose

This file implements the GRU driver's `/proc/sgi_uv/gru` interfaces for statistics, microcode operation timing, debug options, active CCH status, and GRU chiplet resource status.

## Important APIs/Data Structures

- `gru_proc_init()` creates the proc subtree and entries; `gru_proc_exit()` removes it.
- `statistics_show()` prints `struct gru_stats_s` counters, while `statistics_write()` clears them.
- `mcs_statistics_show()` reports `mcs_op_statistics[]` count, average clocks, and max clocks for CCH/TFH/TGH operations.
- `options_show()` and `options_write()` expose `gru_options` bit flags.
- `cch_seq_ops` and `gru_seq_ops` iterate GIDs and call `cch_seq_show()` or `gru_seq_show()`.

## Control Flow

Initialization creates `statistics`, `mcs_statistics`, `debug_options`, `cch_status`, and `gru_status` under `sgi_uv/gru`. Single-file entries use `single_open()` and seq helpers; status tables use custom seq operations that iterate from gid zero to `gru_max_gids`. Writes to the stats files zero the associated global counters, while writes to `debug_options` parse a user-supplied integer into `gru_options`.

## Dependencies

The file depends on Linux procfs/seq_file/uaccess APIs and on `grutables.h` for `gru_stats`, `mcs_op_statistics`, `gru_base`, `GID_TO_GRU()`, GTS fields, resource constants, and option bits. `grulib.h` supplies related GRU ABI definitions.

## Integration Points

The statistics reflect `STAT()` increments throughout GRU context, TLB, interrupt, copy, and message-queue code. `debug_options` drives tracing/stat collection in the rest of the driver. `cch_status` inspects active `gs_gts[]` entries from `grumain.c`, and `gru_status` reports resource bitmap availability from each `struct gru_state`.

## Risks

The status iterators read live GRU/GTS state without taking every underlying lock, so output is diagnostic and may race with context load/unload. `statistics_write()` and `mcs_statistics_write()` clear global counters without partial preservation. The CCH status line appears to print DSR bytes using `ts_cbr_au_count * GRU_DSR_AU_BYTES`, which should be reviewed because it may intend `ts_dsr_au_count`.

## Test/Build Signals

Build signals are procfs API compatibility and successful references to all counters in `struct gru_stats_s`. Runtime signals include the presence of `/proc/sgi_uv/gru/statistics`, writable counter reset behavior, readable option bitmask, and changing context/resource rows as GRU contexts are mapped and unmapped.
