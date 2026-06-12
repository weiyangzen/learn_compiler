# Research: sources/linux/include/trace/events/jbd2.h

## Purpose
`jbd2.h` defines JBD2 journaling tracepoints for checkpointing, commit phases, handle lifecycle, statistics, log tail updates, superblock writes, stalls, and shrinker activity.

## Important APIs/data structures
- `TRACE_SYSTEM` is `jbd2`.
- Trace events: `jbd2_checkpoint`, `jbd2_end_commit`, `jbd2_submit_inode_data`, `jbd2_handle_extend`, `jbd2_handle_stats`, `jbd2_run_stats`, `jbd2_checkpoint_stats`, `jbd2_update_log_tail`, `jbd2_write_superblock`, `jbd2_lock_buffer_stall`, `jbd2_shrink_scan_exit`, `jbd2_shrink_checkpoint_list`, `jbd2_start_commit`, `jbd2_commit_locking`, `jbd2_commit_flushing`, `jbd2_commit_logging`, `jbd2_drop_transaction`, `jbd2_handle_start`, `jbd2_handle_restart`, `jbd2_shrink_count`, `jbd2_shrink_scan_enter`
- Event classes/templates: `jbd2_commit`, `jbd2_handle_start_class`, `jbd2_journal_shrink`
- Event classes and events record device, transaction id, sync flag, handle type/line/credits, timing stats, checkpoint stats, block numbers, shrink counts, and buffer stall location.

## Control flow
JBD2 emits events through transaction start/commit/drop/end, handle start/extend/restart/stats, checkpoint and shrinker scans, and log metadata updates.

## Dependencies
- Direct includes: `linux/jbd2.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/jbd2.h` and `linux/tracepoint.h`; payloads depend on journal, transaction, handle, and superblock structures.

## Integration points
Used primarily by ext4/JBD2 diagnostics to analyze commit latency, journal pressure, and checkpoint behavior.

## Risks
Transaction ids and timings require ordered trace correlation; high-frequency journaling workloads can produce substantial output.

## Test/build signals
Build signal is JBD2/ext4 tracepoint compatibility; runtime signal is `events/jbd2/*` under filesystem write workloads.
