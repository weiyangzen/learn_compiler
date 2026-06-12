# Research: sources/linux/drivers/media/platform/st/sti/bdisp/bdisp-debug.c

## Purpose
`bdisp-debug.c` implements debugfs and performance instrumentation for the STi BDISP 2D blitter driver. It records hardware processing durations and exposes decoded node state, raw node words, last request details, live registers, and timing statistics through debugfs files.

## Important APIs/Data Structures
- `bdisp_dbg_perf_begin()` stores the hardware start timestamp in `bdisp->dbg.hw_start`.
- `bdisp_dbg_perf_end()` updates last/min/max/total hardware duration counters.
- Dump helpers decode BDISP node fields: `bdisp_dbg_dump_ins()`, `bdisp_dbg_dump_tty()`, `bdisp_dbg_dump_sty()`, `bdisp_dbg_dump_fctl()`, `bdisp_dbg_dump_rsf()`, `bdisp_dbg_dump_rzi()`, and `bdisp_dbg_dump_ivmx()`.
- `last_nodes_show()`, `last_nodes_raw_show()`, `last_request_show()`, `regs_show()`, and `perf_show()` back debugfs show files.
- `bdisp_debugfs_create()` creates a per-device debugfs directory and files; `bdisp_debugfs_remove()` removes it.
- Conversion constants `bdisp_rgb_to_yuv[]` and `bdisp_yuv_to_rgb[]` are imported from `bdisp-filter.h` for matrix decoding.

## Control Flow
The performance path brackets hardware processing: begin captures `ktime_get()`, end computes elapsed microseconds and updates aggregate counters. Debugfs read paths use `seq_file` show callbacks. Node readers walk `bdisp->dbg.copy_node[]` until `MAX_NB_NODE`, a NULL node, or a node with no next instruction pointer; they print either decoded fields or raw 32-bit words. Request reporting prints the last copied request’s source/destination formats, crop/size, and flip flags. Register reporting resumes runtime PM, reads static/plugs/node/filter registers with `readl()`, and then releases runtime PM.

## Dependencies
The file depends on debugfs, seq_file show attributes, runtime PM, V4L2 pixel formats, BDISP device/request/node structures from `bdisp.h`, register macros from `bdisp-reg.h`, and color-conversion tables from `bdisp-filter.h`.

## Integration Points
The main BDISP driver calls debugfs create/remove during device lifetime and calls perf begin/end around hardware jobs. Other BDISP code must populate `bdisp->dbg.copy_node` and `bdisp->dbg.copy_request` for the debugfs snapshots to be meaningful. The register dump integrates with runtime PM so register access wakes the IP block before reading.

## Risks
Debugfs readers inspect copied request/node snapshots without visible locking in this file, so data consistency depends on how the snapshots are updated elsewhere. `regs_show()` can fail to wake the IP and then reports only a message. Register and node decoding is tightly coupled to `bdisp-reg.h`; stale bit definitions produce misleading diagnostics. Performance FPS calculations divide by recorded durations, so duration initialization must avoid zero where division occurs.

## Test/Build Signals
Build requires debugfs and BDISP structures/register macros. Runtime validation should create `/sys/kernel/debug/<BDISP_NAME><id>/` entries, run blit requests, verify non-empty decoded and raw node dumps, confirm register dumps wake and release runtime PM, and inspect performance counters after multiple requests.
