# Research: sources/linux/tools/lib/perf/include/perf/schedstat-v17.h

## Purpose

`schedstat-v17.h` defines the scheduler-statistics X-macro field catalog for version 17. It updates domain imbalance reporting while keeping the common CPU counters and load-balance categories.

## Important APIs and Data Structures

The CPU field list matches the earlier versions: yield, scheduling, wakeup, runtime, wait delay, and timeslice counters. Domain field entries cover busy, idle, newly idle, active load balance, sched-balance exec/fork placeholders, and wakeup movement. Version 17 splits the old single imbalance counter into load, utilization, task-count, and misfit imbalance fields for each load-balance category.

## Control Flow

The file is expanded by includers through the X-macro pattern. Defining `CPU_FIELD` emits CPU entries; defining `DOMAIN_FIELD` emits domain entries; optional category and derived macros emit presentation groups and computed success/average rows.

## Dependencies

The includer supplies macro definitions and the Linux integer types. `event.h` uses this file to build `perf_record_schedstat_cpu_v17` and `perf_record_schedstat_domain_v17`.

## Integration Points

The v17 structures are part of the versioned schedstat union in `event.h`. Formatters or parsers can use the descriptions, format strings, percentage flags, and version token to display records without duplicating the field catalog.

## Risks

The ABI changed from one imbalance field to four typed imbalance fields, so version checks are mandatory. Treating v17 data as v15/v16 would shift every following field and corrupt interpretation. Derived metrics still refer to count/balanced/failed/gained fields and must ignore the expanded imbalance details unless explicitly needed.

## Test and Build Signals

Compilation through `event.h` validates macro compatibility. Runtime signals should include successful parsing of version-17 schedstat records, correct field counts after the imbalance split, and display output that labels load, utilization, task, and misfit imbalance separately.
