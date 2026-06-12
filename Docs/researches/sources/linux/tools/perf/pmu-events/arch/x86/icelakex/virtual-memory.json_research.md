# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/virtual-memory.json

## Purpose
This JSON file defines 22 Ice Lake Xeon core PMU events for virtual-memory behavior. It focuses on data and instruction TLB misses, STLB hits, page-walk completion by page size, page-walk active and pending cycles, and TLB flush attempts.

## Important APIs/data structures
The file is a JSON array of core event objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. The main event families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, and `TLB_FLUSH`; `CounterMask: "1"` is used for active-cycle variants such as `DTLB_LOAD_MISSES.WALK_ACTIVE`.

## Control flow
The file has no executable branches. Perf tooling parses the array and makes the events available by name. At runtime, a user selects an event such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K`; perf programs the core PMU event select and umask, optionally applying the counter mask for cycle-qualified events.

## Dependencies
These entries depend on the Ice Lake Xeon core PMU encoding for event codes `0x08`, `0x49`, `0x85`, and `0xBD`. They also depend on perf's event parser understanding optional fields such as `CounterMask` and `SampleAfterValue`. Because the file has no explicit `Unit`, it relies on the architecture's default core PMU context.

## Integration points
The events integrate with perf list/stat/record for diagnosing translation overhead. They are likely inputs to top-down or memory-bound metrics that estimate page-walk pressure, TLB flush overhead, and load/store/code translation misses. They complement memory and cache event files by separating address-translation stalls from data-cache stalls.

## Risks
Several event names share the same event code and umask but differ by counter mask or intended interpretation, such as pending versus active page-walk cycles. Treating page-walk completion events as faults would be wrong because the descriptions say walks can end with or without a fault. STLB-hit counts and walk counts should not be added blindly because they represent different miss paths.

## Test/build signals
Signals include valid JSON parsing, successful generated event tables, and `perf list` showing the DTLB, ITLB, and TLB flush events for Ice Lake Xeon. Runtime smoke tests can use `perf stat -e DTLB_LOAD_MISSES.WALK_COMPLETED,ITLB_MISSES.STLB_HIT,TLB_FLUSH.STLB_ANY` on supported hardware and confirm counters can be scheduled on core counters `0,1,2,3`.
