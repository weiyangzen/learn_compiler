# Research: sources/linux/drivers/s390/cio/qdio_debug.c

## Purpose
`qdio_debug.c` implements QDIO debug infrastructure: s390 debug feature buffers, per-device debug areas, debugfs queue-state files, SSQD dumps, and performance counter control.

## Important APIs and Data Structures
- Defines global `qdio_dbf_setup` and `qdio_dbf_error`.
- Provides `qdio_allocate_dbf()`, `qdio_setup_debug_entries()`, `qdio_shutdown_debug_entries()`, `qdio_debug_init()`, and `qdio_debug_exit()`.
- Uses `struct qdio_dbf_entry` list to reuse per-device debug feature areas by name.
- Implements seq-file show/write paths for queue state, SSQD, and performance statistics.

## Control Flow
- Init creates `/sys/kernel/debug/qdio` and global debug feature areas.
- Allocation creates or reuses a per-device debug area named `qdio_<dev_name>`.
- Establish creates debugfs files: `statistics`, `ssqd`, and one file per input/output queue.
- Queue-state show reads buffer states through `debug_get_buf_state()` and renders symbolic SLSB state output.
- Writing `0` or `1` to statistics disables/resets or enables performance counters.

## Dependencies
- Depends on Linux debugfs, seq_file, uaccess, s390 debug features, QDIO state definitions, and `qdio_get_ssqd_desc()`.

## Integration Points
- `qdio_main.c` initializes/exits this subsystem and calls setup/shutdown around QDIO establish/shutdown.
- `qdio_setup.c`, `qdio_main.c`, and thinint code use debug macros declared in `qdio_debug.h`.
- Operators and tests can inspect queue state and counters through debugfs.

## Risks
- Debugfs paths expose live queue state; show functions must tolerate devices being shut down or counters disabled.
- The per-device debug-feature list is global and must be cleared before debug areas are unregistered.
- Queue state reads may trigger SIGA sync via `debug_get_buf_state()`, so debug inspection has side effects.

## Test/Build Signals
- Build requires CONFIG_DEBUG_FS-compatible APIs and s390 debug feature support.
- Runtime checks should verify debugfs creation/removal, per-device DBF reuse, statistics toggling/reset, SSQD dumps, queue state rendering for all known SLSB states, and cleanup on module exit.
