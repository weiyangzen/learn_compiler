# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_log_types.h

## Purpose
Defines GuC log state types used by the log implementation and downstream diagnostic consumers.

## Important APIs/Data Structures
- `struct xe_guc_log_snapshot` stores a chunked host copy of the log BO, timestamps, log level, firmware versions, and firmware path.
- `struct xe_guc_log` stores the active log level, GuC log BO, and per-buffer stats for sampled overflow, overflow, and flush counters.

## Control Flow
The header has no executable control flow. It defines ownership expectations: snapshots are allocated/captured by log code and must be freed by callers; the live log object owns a BO managed through driver lifecycle.

## Dependencies
Includes Linux types, GuC log ABI definitions, and Xe UC firmware version types. It forward declares `struct xe_bo`.

## Integration Points
Embedded in `struct xe_guc`. Snapshot pointers are used by CT error/dead-state and devcoredump paths. Stats are updated when GuC log buffer status is sampled.

## Risks
Snapshot chunks are `void **`, so size bookkeeping must be correct during copy and free. The firmware path is stored as a pointer, so it assumes the underlying firmware path string outlives the snapshot use.

## Test/Build Signals
Build validates firmware type inclusion. Runtime signals include successful snapshot capture/free without leaks, coherent devcoredump output, and correct overflow stat accounting.
