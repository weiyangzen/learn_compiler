# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/other.json

## Purpose

`other.json` defines a small set of Haswell-X PMU events that do not fit the larger cache, memory, frontend, pipeline, or uncore files. The events cover privilege-level cycle accounting and split/uncacheable lock duration, supporting OS/kernel utilization and lock-contention diagnostics.

## Important APIs and Data Structures

- The file is a JSON array of 4 event objects.
- Standard event fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- `CPL_CYCLES.RING0` counts unhalted cycles while the thread executes in ring 0.
- `CPL_CYCLES.RING123` counts unhalted cycles while the thread executes outside ring 0.
- `CPL_CYCLES.RING0_TRANS` uses `CounterMask: 1` and `EdgeDetect: 1` to count transitions or intervals between processor halts while the thread is in ring 0.
- `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` counts cycles where L1D and L2 are locked due to uncacheable or split locks.

## Control Flow

The file is declarative. Perf's build process turns each JSON object into an event table entry, and runtime perf commands resolve the event name into selector, umask, and optional edge/counter-mask programming. The diagnostic flow is simple: OS utilization metrics can compare ring 0 and non-ring-0 cycles, while lock-contention investigations can inspect split or uncacheable lock duration.

## Dependencies

These events depend on Haswell-X PMU encodings for event codes `0x5C` and `0x63`, generic counter availability, and perf support for edge detection and counter masks. Derived metrics in `hsx-metrics.json` use the privilege-cycle events for kernel utilization and kernel CPI style metrics, and lock-related top-down formulas may rely on split-lock duration.

## Integration Points

The events integrate with direct `perf stat` measurements and with derived Haswell-X system and lock metrics. `CPL_CYCLES.*` links pipeline cycle accounting to OS/user privilege breakdowns, while `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` connects memory ordering and cache-lock behavior to higher-level lock contention or memory-latency analysis.

## Risks

The small file size makes missing coverage easy to overlook. `CPL_CYCLES` interpretation depends on privilege-level filtering and can be confused with process scheduling or idle behavior if normalized incorrectly. The transition event relies on `EdgeDetect` and `CounterMask`; dropping either modifier changes its meaning. Split-lock duration is hardware- and workload-specific, so zero counts may mean either no pathology or lack of applicable execution.

## Test and Build Signals

Build signals are valid JSON and successful PMU table generation. Runtime checks should show all four events in `perf list` for Haswell-X. Representative `perf stat` runs should resolve `CPL_CYCLES.RING0`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`; a kernel-heavy workload should move ring 0 cycles, and a synthetic split-lock or uncacheable-lock workload should exercise the lock-duration event if the platform permits it.
