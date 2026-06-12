# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.c

## Purpose
`intel_guc_log_debugfs.c` exposes GuC log buffers, load-error logs, log level control, and relay control through debugfs.

## Important APIs/Data Structures
The exported API is `intel_guc_log_debugfs_register()`. Local helpers implement dynamic dump sizing, `guc_log_dump_show()`, `guc_load_err_log_dump_show()`, `guc_log_level_get/set()`, and file operations for `guc_log_relay`. Debugfs entries are `guc_log_dump`, `guc_load_err_log_dump`, `guc_log_level`, and `guc_log_relay`.

## Control Flow
Dump size calculation estimates text expansion from the underlying GEM object. Dump show handlers call `intel_guc_log_dump()` with regular or load-error selection. The log-level file reads/writes `intel_guc_log_get_level()` and `intel_guc_log_set_level()` when a log VMA exists. Opening the relay requires GuC readiness and calls `intel_guc_log_relay_open()`. Writing `1` starts relay streaming; other values flush. Release closes the relay.

## Dependencies
It depends on Linux file operations, DRM print helpers, GT debugfs wrappers, `intel_guc`, `intel_guc_log`, and `intel_uc` load-error log state.

## Integration Points
This file is registered by `intel_guc_debugfs_register()`. It is the userspace-facing control surface for the relay APIs implemented in `intel_guc_log.c`.

## Risks
Debugfs access is diagnostic but can affect live logging: changing levels sends GuC commands, opening relay creates relayfs buffers, and writes trigger starts/flushes. Dump sizing is an estimate, so debug builds warn if `seq_file` overflows.

## Test/Build Signals
Build coverage checks debugfs attribute macros and file operation prototypes. Runtime signals include file creation only when GuC is supported, `-ENODEV` when logs are unavailable or GuC is not ready, and overflow warnings from undersized seq buffers in debug GEM builds.
