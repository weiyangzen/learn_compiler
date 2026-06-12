# Research: sources/linux/fs/gfs2/trace_gfs2.h

## Purpose
`trace_gfs2.h` defines GFS2 tracepoints for glock state changes, lock queues and timings, log pin/flush/reservation activity, AIL flushes, block mapping, iomap operations, block allocation, and multi-block reservations.

## Important APIs/data structures
The file defines symbolic printers for DLM/glock states, block allocation states, reservation actions, and glock flags. Trace events include `gfs2_glock_state_change`, `gfs2_glock_put`, `gfs2_demote_rq`, `gfs2_promote`, `gfs2_glock_queue`, `gfs2_glock_lock_time`, `gfs2_pin`, `gfs2_log_flush`, `gfs2_log_blocks`, `gfs2_ail_flush`, `gfs2_bmap`, `gfs2_iomap_start`, `gfs2_iomap_end`, `gfs2_block_alloc`, and `gfs2_rs`.

## Control flow
Runtime code calls generated `trace_gfs2_*` functions at key state transitions. Each `TRACE_EVENT` captures stable fields in `TP_fast_assign`, then formats them through `TP_printk` for ftrace/perf consumers. The bottom of the header sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` before including `trace/define_trace.h`.

## Dependencies
The header depends on Linux tracepoint infrastructure, buffer heads, DLM constants, GFS2 on-disk constants, writeback, iomap, and internal `incore.h`, `glock.h`, and `rgrp.h` definitions. It must be included with the usual trace header guard and multi-read conventions.

## Integration points
Allocator code emits `gfs2_block_alloc` and `gfs2_rs`; transaction/log code emits pin and log events; glock code emits lock state and queue events; mapping code emits bmap and iomap events. These events are diagnostics for performance, correctness, and cluster lock contention.

## Risks
Tracepoint fields dereference GFS2 objects, so callers must supply live `gfs2_glock`, `gfs2_inode`, `gfs2_rgrpd`, or `gfs2_bufdata` objects. Formatting types must match field widths to avoid trace corruption. The snapshot shows duplicated assignments/macro text in `gfs2_promote` and `gfs2_bmap`, which should be treated as a build signal for trace macro syntax.

## Test/build signals
Build coverage must compile trace event generation, not just include the header. Runtime validation can enable GFS2 tracepoints via ftrace, then perform lock acquisition, allocation, iomap reads/writes, log flushes, and reservation creation to confirm event payloads are nonzero and stable.
