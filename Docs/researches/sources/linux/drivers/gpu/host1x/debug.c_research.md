# Research: sources/linux/drivers/gpu/host1x/debug.c

## Purpose
Provides host1x debugfs/status output and panic-style dumps for syncpoints, channels, FIFOs, CDMA, and hardware locks.

## Important APIs/data structures
`host1x_debug_output()`, `host1x_debug_cont()`, `host1x_debug_init()`, `host1x_debug_deinit()`, `host1x_debug_dump()`, and the global `host1x_debug_trace_cmdbuf` drive debug output.

## Control flow
Debugfs creates `status`, `status_all`, trace controls, and timeout controls. Reads resume runtime PM, print mlocks and syncpoints, then enumerate allocated channels and call per-generation debug ops under channel CDMA and debug locks.

## Dependencies
Uses debugfs, seq_file, runtime PM, channel lookup, syncpoint reads, and hardware debug callbacks from `dev.h`.

## Integration points
Called from `dev.c` during probe/remove and from CDMA timeout handling to capture state before recovery.

## Risks
Debug output touches live MMIO and channel CDMA state, so lock ordering with CDMA/debug locks matters. Runtime PM failures silently skip portions of status output.

## Test/build signals
Runtime signals are readable debugfs files, ftrace command-buffer traces when enabled, and printk dumps during timeout recovery.
