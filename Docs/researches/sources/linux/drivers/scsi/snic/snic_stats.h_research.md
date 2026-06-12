# Research: sources/linux/drivers/scsi/snic/snic_stats.h

## Purpose
This header defines `snic` driver statistics grouped by I/O, abort, reset, firmware, and miscellaneous categories, plus small helpers to update active-I/O and completion counters.

## Important APIs/Data Structures
`struct snic_stats` aggregates `snic_io_stats`, `snic_abort_stats`, `snic_reset_stats`, `snic_fw_stats`, and `snic_misc_stats`. Counters are mostly `atomic64_t` to allow updates from interrupt, workqueue, and SCSI contexts. It declares debugfs integration functions `snic_stats_debugfs_init()` and `snic_stats_debugfs_remove()`.

## Control Flow
The inline helpers update counters during request submission and completion. `snic_stats_update_active_ios()` observes and updates maximum active I/O count, then increments total I/O count. `snic_stats_update_io_cmpl()` decrements active count and either decrements the skip counter or increments completed-I/O count.

## Dependencies
The header depends on `SNIC_MAX_SG_DESC_CNT` being defined before it is included, which is satisfied through the local include order in `snic.h`. Debugfs function declarations are implemented only when debugfs support is built in.

## Integration Points
`snic_scsi.c`, `snic_io.c`, `snic_isr.c`, `snic_res.c`, and `snic_debugfs.c` update or display these counters. The stats structure is embedded in `struct snic`.

## Risks
The max-active update is a simple read/set sequence rather than compare-exchange, so concurrent submitters can race on the exact maximum value. `io_cmpl_skip` exists both in `struct snic` and inside `struct snic_stats`, so users must update the intended one consistently.

## Test/Build Signals
Build coverage requires the stats header to be included after core `snic` constants. Runtime signals include debugfs stats output, correct active/completed counts across reset-stat operations, and no underflow of active I/O counters during cleanup.
