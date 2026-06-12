# Research: sources/linux/tools/lib/perf/include/perf/schedstat-v16.h

## Purpose

`schedstat-v16.h` is the scheduler-statistics field catalog for version 16. It preserves the CPU counters from version 15 while defining the version-16 domain ordering and derived load-balance metrics.

## Important APIs and Data Structures

The file emits `CPU_FIELD` records for yield, legacy array expansion, schedule counts, idle schedule percentage, wakeup counts, local wakeup percentage, runqueue CPU time, run delay, and timeslices. Domain records cover busy, idle, newly idle, active load balance, sched-balance exec/fork placeholders, and wakeup movement counters. Optional derived entries calculate success counts and average pulled tasks.

## Control Flow

Like the other schedstat files, it has no runtime flow. The includer controls expansion by defining macros before inclusion. `CPU_FIELD`, `DOMAIN_FIELD`, `DOMAIN_CATEGORY`, `DERIVED_CNT_FIELD`, and `DERIVED_AVG_FIELD` choose which pieces are materialized.

## Dependencies

It requires macro definitions and integer typedefs from the including context. `event.h` includes it to define `perf_record_schedstat_cpu_v16` and `perf_record_schedstat_domain_v16` structures.

## Integration Points

The file integrates with perf schedstat records through the versioned unions in `event.h`. Its descriptions and format strings also allow a formatter to display raw and derived load-balancing statistics consistently.

## Risks

Version 16 differs from v15 in domain category order, starting with busy instead of idle. One derived field is named `newidle_lb_avg_count` while the description matches average pulled tasks, so consumers expecting the v15/v17 name must handle the version-specific spelling.

## Test and Build Signals

Build inclusion in `event.h` verifies that all macro invocations are syntactically valid as struct fields. Runtime validation should assert version-16 domain records parse with busy-first ordering and that derived metrics reference existing v16 field names.
