# Research: sources/linux/drivers/scsi/qedf/qedf_debugfs.c

## Purpose

`qedf_debugfs.c` implements optional `CONFIG_DEBUG_FS` diagnostics for QEDF hosts. It creates a driver root and per-host files for fastpath interrupt counts, I/O trace history, debug mask control, stop-on-error control, driver/session stats, stat clearing, and firmware offload stats.

## Important APIs and Data Structures

- `qedf_dbg_init()` and `qedf_dbg_exit()` create/remove the top-level debugfs directory.
- `qedf_dbg_host_init()` and `qedf_dbg_host_exit()` create/remove per-host `host%u` directories and files from `qedf_debugfs_ops`.
- `qedf_debugfs_ops` lists `fp_int`, `io_trace`, `debug`, `stop_io_on_error`, `driver_stats`, `clear_stats`, and `offload_stats`.
- `qedf_dbg_fops` maps those files to read/write or seq-file handlers through macros from `qedf_dbg.h`.
- `qedf_io_trace_show()` dumps the ring of `struct qedf_io_log` entries.
- `qedf_driver_stats_show()` reports local port, FIP, VLAN, SGE, command-manager, and offloaded remote-port state.
- `qedf_offload_stats_show()` queries firmware via `qed_ops->get_stats()`.

## Control Flow

Initialization creates a debugfs root and then per-host entries. Non-seq files allocate or fill a small buffer and use `simple_read_from_buffer()`; writes parse user input or act as stubs. Seq files use `single_open()` with the `qedf_ctx` as private data.

The `debug` file reads/writes the global `qedf_debug` mask, with value `1` restoring `QEDF_DEFAULT_LOG_MASK`. `stop_io_on_error` reads a per-adapter boolean and accepts `false`, `true`, or `now`; `now` sets `QEDF_DBG_STOP_IO`. `io_trace` locks `io_trace_lock`, starts at the current ring index, and prints every trace slot. `driver_stats` walks `qedf->fcports` under RCU and prints rport state and queue counters. `clear_stats` zeroes slow/fast SGE counters. `offload_stats` allocates a stats object, asks firmware for counters, prints them, and frees it.

## Dependencies

The file depends on debugfs, seq_file, user-copy helpers, vmalloc, module ownership, `qedf.h`, and `qedf_dbg.h`. It also uses libfcoe/libfc enum assumptions for human-readable state name arrays and calls external QED FCoE stats operations through `qed_ops`.

## Integration Points

- Host setup code outside this file passes `qedf_debugfs_ops` and `qedf_dbg_fops` to `qedf_dbg_host_init()`.
- I/O tracing data is populated by `qedf_io.c` through `qedf_trace_io()`.
- FIP and rport state reported here is maintained by the FIP, discovery, and I/O paths.
- `stop_io_on_error` directly affects `qedf_queuecommand()` and error-detection behavior through `QEDF_DBG_STOP_IO` and `qedf->stop_io_on_error`.

## Risks

- State name arrays assume libfcoe/libfc enum ordering and can go out of bounds if kernel enum values change or invalid states are stored.
- Several debugfs reads expose live driver state with limited locking; output can race with teardown or rport changes despite RCU use for `fcports`.
- `qedf_dbg_stop_io_on_error_cmd_write()` copies six bytes regardless of `count`, so very short writes depend on user-copy behavior.
- `qedf_dbg_clear_stats_cmd_read()` computes `cnt - *ppos` with `cnt` initialized to zero, which is unusual for a read stub.
- Debugfs is diagnostic-only and compiled out when `CONFIG_DEBUG_FS` is disabled.

## Test/Build Signals

- Build both `CONFIG_DEBUG_FS=y` and disabled configurations to validate file-operation generation and stubs.
- Runtime signals include debugfs files appearing under the driver root, successful debug mask writes, I/O trace output when `qedf_io_tracing` is enabled, stop-on-error gating queuecommand, and firmware stats reads from `offload_stats`.
