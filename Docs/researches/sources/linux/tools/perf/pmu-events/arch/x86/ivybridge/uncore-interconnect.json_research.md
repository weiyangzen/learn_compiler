# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/uncore-interconnect.json

## Purpose

This file defines Ivy Bridge ARB uncore interconnect and tracker events. The nine descriptors expose arbitration tracker occupancy, request counts, coherency tracker occupancy, eviction/write request classes, and socket uncore clock cycles.

## Important APIs/Data Structures

The file is a JSON array of event descriptors with `EventName`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Counter`, `CounterMask`, and `BriefDescription`. All entries target `Unit: ARB`. Key families are `UNC_ARB_COH_TRK_OCCUPANCY.*`, `UNC_ARB_COH_TRK_REQUESTS.*`, `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_TRK_REQUESTS.*`, and `UNC_CLOCK.SOCKET`.

## Control Flow

Perf's pmu-events build converts these descriptors into uncore aliases. Runtime control is selected by the alias name: perf programs the ARB PMU with the encoded event and unit mask, using counter-mask fields where present to count thresholded occupancy cycles instead of raw requests.

## Dependencies

The data depends on Ivy Bridge ARB uncore PMU definitions and Linux perf support for package-scoped uncore units. `UNC_CLOCK.SOCKET` is a support counter for normalizing uncore activity by socket clock cycles. Occupancy events depend on precise hardware definitions of the ARB trackers and coherency trackers.

## Integration Points

These aliases integrate with uncore performance investigations of interconnect pressure, request queueing, coherency traffic, and socket-level normalization. They are natural companions to CBOX cache events and core offcore-response events when diagnosing whether memory stalls are driven by uncore arbitration pressure.

## Risks

Occupancy and request events are not interchangeable: some count cycles with trackers occupied, while others count request insertions. `CounterMask` can turn an event into a thresholded cycle count such as over-half-full occupancy. Because these are package-level uncore events, per-process attribution is limited and multi-tenant noise can affect measurements.

## Test/Build Signals

Signals include valid JSON, successful generation of ARB uncore aliases, `perf list` visibility for `UNC_ARB_*` and `UNC_CLOCK.SOCKET`, and counts that respond to memory-bandwidth, coherency, write-heavy, and eviction-heavy workloads on Ivy Bridge systems.
