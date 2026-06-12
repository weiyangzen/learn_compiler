# Research: sources/linux/tools/lib/perf/include/perf/schedstat-v15.h

## Purpose

`schedstat-v15.h` is an X-macro catalog for scheduler statistics version 15. It provides CPU and domain field definitions that can be expanded into record layouts, formatters, or derived metrics depending on which macros are defined by the includer.

## Important APIs and Data Structures

There are no functions or standalone structs. The file emits `CPU_FIELD` entries for yield, scheduling, wakeup, runtime, delay, and timeslice counters. Under `DOMAIN_FIELD`, it emits load-balancing counters for idle, busy, newly idle, active load balance, sched-balance exec/fork placeholders, and wakeup movement information. Optional `DOMAIN_CATEGORY`, `DERIVED_CNT_FIELD`, and `DERIVED_AVG_FIELD` calls add grouping labels and computed metrics.

## Control Flow

The file is controlled entirely by preprocessor conditionals. If a caller defines `CPU_FIELD`, CPU fields are expanded. If a caller defines `DOMAIN_FIELD`, domain fields are expanded; optional macros add categories and derived counters at expansion time.

## Dependencies

It assumes the includer provides macro definitions and Linux integer types such as `__u32` and `__u64`. `event.h` includes it to construct `perf_record_schedstat_cpu_v15` and `perf_record_schedstat_domain_v15`.

## Integration Points

The schedstat v15 entries feed perf schedstat record unions in `event.h`. The descriptor strings, printf formats, percent flags, base fields, and version token provide enough metadata for consumers that generate display or derived values.

## Risks

Field order is the ABI. Version 15 has idle-domain fields before busy-domain fields, unlike later versions. Derived counters depend on the named base fields, so renaming or reordering without matching consumers can break both binary layout and reporting.

## Test and Build Signals

A useful build signal is successful inclusion from `event.h` with `CPU_FIELD` and `DOMAIN_FIELD` mapped to struct fields. Runtime validation would compare parsed version-15 schedstat records against expected field counts, ordering, and derived load-balance calculations.
