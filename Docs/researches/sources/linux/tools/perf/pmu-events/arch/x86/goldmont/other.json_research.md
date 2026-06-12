# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/other.json

## Purpose

`other.json` defines five Goldmont core PMU aliases that do not fit cleanly into the cache, memory, floating-point, or frontend category files. The events cover broad fetch stalls, instruction TLB fill-pending fetch stalls, and hardware interrupt delivery/masking states.

## Important APIs/data structures

The top-level JSON value is an array of five event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`.

The aliases are:

- `FETCH_STALL.ALL` for cycles stalled due to any fetch stall.
- `FETCH_STALL.ITLB_FILL_PENDING_CYCLES` for fetch stalls while an ITLB fill is pending.
- `HW_INTERRUPTS.RECEIVED` for hardware interrupts received.
- `HW_INTERRUPTS.MASKED` for hardware interrupts masked.
- `HW_INTERRUPTS.PENDING_AND_MASKED` for hardware interrupts pending while masked.

## Control flow

There is no in-file control flow. Perf imports the objects into generated event tables and maps selected aliases to raw Goldmont core PMU programming values. The aliases are independent raw events grouped by category rather than by algorithm.

## Dependencies

The file depends on perf's event JSON schema, Goldmont model matching, and hardware definitions for fetch stall and hardware interrupt PMU events. It also depends on interrupt masking behavior as exposed by the core PMU, which may be affected by OS scheduling and interrupt routing.

## Integration points

`FETCH_STALL.*` integrates with `frontend.json`, especially `ICACHE.*` and `DECODE_RESTRICTION.*`, to distinguish frontend stalls due to ITLB fill from broader fetch stalls. `HW_INTERRUPTS.*` integrates with system-level perf analysis where interrupt delivery, interrupt masking, or pending masked interrupts may explain latency or workload jitter.

## Risks

`FETCH_STALL.ALL` is broad and can hide distinct root causes unless paired with more specific frontend, cache, and virtual-memory events. Interrupt events are sensitive to OS configuration, CPU affinity, interrupt routing, and workload timing, so they can vary between runs even with identical user code. Counts for masked or pending interrupts should not be interpreted without checking kernel and platform interrupt behavior.

## Test/build signals

Structural validation should parse the JSON and confirm five event objects. Build validation is perf PMU event table generation. Runtime validation should check `perf list` for `FETCH_STALL.*` and `HW_INTERRUPTS.*`, then use frontend-stress workloads and controlled interrupt activity on Goldmont hardware to confirm aliases can be selected and counted.
