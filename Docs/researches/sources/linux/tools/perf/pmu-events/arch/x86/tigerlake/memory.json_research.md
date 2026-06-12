# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/memory.json

## Purpose

This JSON file defines Tiger Lake memory-latency, L3-miss stall, memory-ordering, transactional-memory, and load-latency sampling PMU events for perf.

## Important APIs and Data Structures

The file is an array of 23 event records. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `MSRIndex`, `MSRValue`, `Data_LA`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Event families include `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.

## Control Flow

Perf maps each event name to the selector, optional umask, and optional MSR filter. Load-latency events share `EventCode: 0xcd` and use MSR filter values to select latency thresholds greater than 4, 8, 16, 32, 64, 128, 256, or 512 cycles; `Data_LA` marks them as capable of reporting load addresses. Transactional-memory records count RTM starts, commits, aborts, and abort reasons.

## Dependencies

The file depends on Tiger Lake core PMU semantics, load-latency MSR filtering, and perf's data-address sampling support. Transactional-memory events depend on the CPU and kernel exposing RTM-related PMU behavior. The event set also depends on core counter inventory from `counter.json`.

## Integration Points

These events integrate with cache events for understanding miss cost, with virtual-memory events for distinguishing page-walk from memory latency, and with pipeline events for stall attribution. The load-latency records are useful in perf mem-style analysis where the sampled address matters.

## Risks

Load-latency events are sampled and thresholded, so they should not be interpreted as all loads. MSR threshold values must be preserved exactly. RTM events may be unavailable or quiet on systems where TSX/RTM is disabled by microcode or policy. `CYCLE_ACTIVITY.STALLS_L3_MISS` overlaps conceptually with cache miss counters but measures stall cycles, not misses.

## Test/Build Signals

Build validation should preserve MSR threshold fields and data-address capability. Runtime signals include pointer-chasing workloads increasing high-threshold load-latency samples, L3-miss workloads increasing `CYCLE_ACTIVITY.STALLS_L3_MISS`, and transactional tests affecting `RTM_RETIRED.*` only when RTM is enabled.
