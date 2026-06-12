# Research: sources/linux/tools/lib/perf/include/internal/evsel.h

## Purpose
Defines libperf's internal event selector state and sample-ID support structures.

## Important APIs/Data Structures
`struct perf_sample_id_period` stores per-thread accumulated period values in both list and hlist nodes. `struct perf_sample_id` maps kernel sample IDs back to evsels and carries CPU/TID/AUX queue metadata plus either a global period or per-thread period hash table. `struct perf_evsel` stores list node, event attributes, CPU maps, thread map, fd/mmap/sample xyarrays, IDs, leader, period list, grouping count, mode flags, and index. Declares lifecycle, fd allocation, read-size, filter, ID allocation, and period-storage helpers.

## Control Flow
Only the safe period-list iteration macro is implemented here. Function behavior is implemented in `evsel.c`.

## Dependencies
Includes Linux types, `linux/perf_event.h`, bool/sys types, and internal cpumap definitions.

## Integration Points
Used by evsel and evlist implementations to share event selector internals while public APIs keep the struct opaque.

## Risks
Flags such as `system_wide`, `requires_cpu`, and `reads_only_on_cpu_idx0` directly steer map propagation in `evlist.c`. Incorrect xyarray dimensions or sample ID lifetime can break reads and ID lookup.

## Test/Build Signals
Tests should validate fd/mmap/sample allocation dimensions, leader/member state, per-thread period cleanup, and propagation effects from each mode flag.
