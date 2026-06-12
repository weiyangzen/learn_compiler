# Research: sources/linux/drivers/platform/raspberrypi/vchiq-interface/vchiq_debugfs.c

## Purpose
This file provides optional debugfs visibility and controls for VCHIQ state and per-client tracing.

## Important APIs/Data Structures
- Global dentries `vchiq_dbg_dir` and `vchiq_dbg_clients` represent `/sys/kernel/debug/vchiq` and its clients directory.
- `debugfs_usecount_show()` reports an instance's aggregate service use count.
- `debugfs_trace_show()` and `debugfs_trace_write()` read and update per-instance tracing.
- `vchiq_dump_show()` delegates full state output to `vchiq_dump_state()`.
- Public hooks are `vchiq_debugfs_init()`, `vchiq_debugfs_deinit()`, `vchiq_debugfs_add_instance()`, and `vchiq_debugfs_remove_instance()`.

## Control Flow
When `CONFIG_DEBUG_FS` is enabled, VCHIQ init creates a top-level `vchiq` directory, a `clients` subdirectory, and a read-only `state` file. Each client instance gets a PID-named subdirectory with `use_count` and read/write `trace` files. Writing `Y`, `y`, or `1` enables trace for all services in the instance; writing `N`, `n`, or `0` disables it. Without debugfs, all public hooks compile as no-ops.

## Dependencies
The implementation depends on Linux debugfs, seq_file helpers, VCHIQ instance accessors from the platform layer, and `vchiq_dump_state()` from the core.

## Integration Points
`vchiq_arm.c` initializes and deinitializes global debugfs entries. `vchiq_dev.c` adds/removes instance directories on `/dev/vchiq` open and release. The core provides state dump content and trace setters.

## Risks
Debugfs is diagnostic-only and not a stable ABI. PID directory names can collide conceptually if stale entries are not removed, though release removes recursively. Trace writes accept only the first byte and ignore invalid values, which is simple but silent.

## Test/Build Signals
With `CONFIG_DEBUG_FS=y`, expected runtime signals are `/sys/kernel/debug/vchiq/state`, `/sys/kernel/debug/vchiq/clients/<pid>/use_count`, and `/trace`. With debugfs disabled, the file should compile to empty hooks and VCHIQ should still probe.
