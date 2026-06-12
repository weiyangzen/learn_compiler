# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/other.json

## Purpose

`other.json` contains Broadwell-DE core events that do not fit cleanly into the cache, frontend, memory, floating-point, or pipeline category files. It covers privilege-level cycle accounting and a high-penalty split/uncacheable lock cycle event.

## Important APIs and Data Structures

- The file is a JSON array of 4 event objects.
- Standard fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- `CPL_CYCLES.RING0` counts unhalted cycles in kernel privilege level.
- `CPL_CYCLES.RING0_TRANS` uses `CounterMask` and `EdgeDetect` to count intervals or transitions into ring 0.
- `CPL_CYCLES.RING123` counts cycles outside ring 0.
- `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` counts cycles where L1 and L2 are locked by uncacheable or split-lock access.

## Control Flow

The file is declarative. Perf generates lookup entries from the JSON and uses them to program core PMU counters for privilege-cycle or lock-cycle measurements. The `RING0_TRANS` entry differs from a plain count because edge detection and counter mask fields define the transition semantics.

## Dependencies

The event definitions depend on Broadwell-DE PMU encodings and perf support for counter mask and edge-detect modifiers. Metrics in `bdwde-metrics.json` can use these events for operating-system and lock-contention analysis, and `counter.json` provides the core counter capacity used to schedule them.

## Integration Points

These events are visible through `perf list` and direct `perf stat -e` measurement. Ring cycle events integrate with system/kernel utilization metrics, while the lock-cycle event integrates with lock-contention and memory-bound analysis, especially when diagnosing split locks or uncacheable locked accesses.

## Risks

Privilege cycle events can be misread if workload time includes interrupts, kernel threads, or virtualization effects. Transition counting depends on correct edge-detect semantics and is not equivalent to total ring-0 cycles. The lock-cycle event indicates a severe condition but does not by itself identify the responsible instruction without additional sampling or correlation.

## Test and Build Signals

Build validation is successful JSON parsing and perf event table generation. Runtime signals include `perf list` showing the four events, `perf stat` reporting plausible ring-0 and ring-123 cycle distribution across user-heavy and syscall-heavy workloads, and lock-cycle counts remaining near zero unless a split-lock or uncacheable-lock workload is intentionally exercised.
