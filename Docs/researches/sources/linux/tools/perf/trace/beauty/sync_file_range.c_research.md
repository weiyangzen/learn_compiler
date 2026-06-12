# Research: sources/linux/tools/perf/trace/beauty/sync_file_range.c

## Purpose
Formats `sync_file_range` flag bitmasks.

## Important APIs/Data Structures
Provides `syscall_arg__scnprintf_sync_file_range_flags` using generated `sync_file_range_flags_array.c` and `SYNC_FILE_RANGE_` names.

## Control Flow
The raw flags argument is decoded as a bitmask through strarray helpers and unknown bits remain visible as hex.

## Dependencies
Depends on generated fs UAPI-derived tables and perf beauty helpers.

## Integration Points
Integrated into perf trace `sync_file_range` syscall decoding.

## Risks
New flags require generator updates. Zero flag behavior depends on the generic flag formatter.

## Test/Build Signals
Build signal is generated table compilation. Runtime signal is symbolic wait/write flags in perf trace.
