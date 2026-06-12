# Research: sources/linux/tools/perf/trace/beauty/perf_event_open.c

## Purpose
Formats `perf_event_open` flag and attribute-size arguments for perf trace.

## Important APIs/Data Structures
Uses `syscall_arg__scnprintf_perf_event_open_flags`, helper tables for `PERF_FLAG_*`, and size decoding for `struct perf_event_attr` ABI versions.

## Control Flow
Flag values are decoded as bitmasks and unknown bits remain numeric. Attribute sizes are compared with known `PERF_ATTR_SIZE_VER*` constants so trace output can show ABI version names.

## Dependencies
Depends on Linux perf event UAPI definitions and perf beauty helpers.

## Integration Points
Integrated into perf trace's decoding of `perf_event_open(attr, pid, cpu, group_fd, flags)` and the attr size field when available.

## Risks
New perf attr ABI sizes or flags require updates, otherwise users see raw numbers. Correctness depends on the copied kernel UAPI matching the traced kernel closely enough.

## Test/Build Signals
Build signal is availability of perf event constants. Runtime signal is readable `PERF_FLAG_*` and attr-size version output.
