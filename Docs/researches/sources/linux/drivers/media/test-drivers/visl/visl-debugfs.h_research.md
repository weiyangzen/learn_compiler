# Research: sources/linux/drivers/media/test-drivers/visl/visl-debugfs.h

## Purpose
`visl-debugfs.h` is the compile-time interface for VISL debugfs bitstream tracing. It exposes real debugfs functions when `CONFIG_VISL_DEBUGFS` is enabled and no-op inline fallbacks otherwise, allowing the core and decoder code to call debugfs hooks unconditionally.

## Important APIs/Data Structures
The header declares functions for debugfs lifecycle (`visl_debugfs_init()`, `visl_debugfs_bitstream_init()`, `visl_debugfs_bitstream_deinit()`, `visl_debugfs_deinit()`), frame tracing (`visl_trace_bitstream()`), and blob cleanup (`visl_debugfs_clear_bitstream()`). It includes `visl.h` and `visl-dec.h` so callers share `struct visl_dev`, `struct visl_ctx`, and `struct visl_run`.

## Control Flow
When `CONFIG_VISL_DEBUGFS` is set, consumers link to `visl-debugfs.c`. When it is not set, initialization returns success and all cleanup/trace calls are empty inline functions. This keeps the main VISL driver flow the same regardless of debugfs configuration.

## Dependencies
The header depends on VISL core and decoder type definitions. The enabled path depends on debugfs implementation in `visl-debugfs.c`; the disabled path has no runtime dependency.

## Integration Points
`visl-core.c` uses initialization and deinitialization functions during probe and release. `visl-video.c` clears bitstream blobs on streamoff. `visl-dec.c` calls `visl_trace_bitstream()` for selected frames.

## Risks
Because the disabled path returns success, callers cannot distinguish "debugfs intentionally unavailable" from successful debugfs setup. This is deliberate but can confuse diagnostics if users expect bitstream files without enabling the configuration.

## Test/Build Signals
Build should succeed both with and without `CONFIG_VISL_DEBUGFS`. In the disabled configuration, VISL should still probe and stream normally, but no debugfs bitstream files should be created.
