# Research: sources/linux/tools/perf/pmu-events/arch/x86/clearwaterforest/frontend.json

## Purpose

`frontend.json` defines two Clearwater Forest frontend PMU aliases for instruction-cache line access and miss behavior. It lets perf users inspect whether the code stream is entering instruction-cache lines and whether those lines are present.

## Important APIs/data structures

The file is a JSON array with two event objects. Both use counters `0,1,2,3,4,5,6,7`, `EventCode: 0x80`, and `SampleAfterValue: 1000003`. The entries are `ICACHE.ACCESSES` with `UMask: 0x3` and `ICACHE.MISSES` with `UMask: 0x2`.

The key schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `BriefDescription`. No explicit `Unit` is present, so the aliases are core PMU records selected by the Clearwater Forest model.

## Control flow

This file contains no code branches. Perf parses both records during event-table generation, and runtime alias lookup maps `ICACHE.ACCESSES` or `ICACHE.MISSES` to the shared event code with the corresponding umask. The two events are variants of the same frontend event selector.

## Dependencies

The file depends on perf's PMU event JSON schema, the Clearwater Forest model mapping, and the hardware definition of event code `0x80` with umasks `0x3` and `0x2`. Sampling defaults depend on perf honoring `SampleAfterValue`.

## Integration points

The aliases integrate with the generated Clearwater Forest x86 PMU table and appear in perf's frontend event category. They complement pipeline and topdown frontend-bound events in `pipeline.json`, providing raw instruction-cache access/miss signals that can explain frontend stalls.

## Risks

Because both events share the same `EventCode`, an incorrect `UMask` would swap or blur access and miss semantics while still passing structural validation. The descriptions are brief, so users may need hardware documentation to interpret exactly what qualifies as a new cache-line access. Event groups that combine many core events must still respect available counters and PMU scheduling limits.

## Test/build signals

The file should parse as a two-object JSON array with event names `ICACHE.ACCESSES` and `ICACHE.MISSES`. Perf table generation should accept both records. Runtime smoke testing on Clearwater Forest hardware should verify that `perf list` shows the aliases and `perf stat -e ICACHE.ACCESSES,ICACHE.MISSES` can open them.
