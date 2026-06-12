# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/counter.json

## Purpose

`counter.json` records the Goldmont core PMU counter inventory for perf. It is metadata rather than a list of measurable event aliases. The file tells perf tooling that the Goldmont core PMU has three fixed counters and four generic programmable counters.

## Important APIs/data structures

The top-level JSON value is an array with one object:

- `Unit: core` identifies the PMU scope.
- `CountersNumFixed: 3` declares three fixed-function counters.
- `CountersNumGeneric: 4` declares four generic counters available for programmable events.

Unlike most other PMU event JSON files in this directory, this object does not contain `EventName`, `EventCode`, or `UMask` because it describes counter capacity rather than a hardware event.

## Control flow

There is no procedural control flow. Perf's PMU event tooling reads this metadata during table generation or model description handling. Runtime scheduling decisions can use the declared fixed and generic counter counts when deciding which event groups can be programmed together on Goldmont core PMUs.

## Dependencies

The file depends on perf's PMU metadata schema and on accurate Goldmont hardware counter-count documentation. It also depends on the surrounding Goldmont event files using `Unit: core` or implicit core events consistently with this counter inventory.

## Integration points

This metadata integrates with the rest of the Goldmont PMU event set by documenting counter capacity for the core PMU. It helps contextualize why event entries in files such as `cache.json`, `frontend.json`, `floating-point.json`, `memory.json`, and `other.json` list counter constraints and why grouped measurements can fail when more programmable events are requested than the hardware can host.

## Risks

If either counter count is wrong, perf may present misleading scheduling expectations or users may build event groups that cannot be measured reliably. Because the file has no aliases, validators that assume every object has `EventName` would falsely flag this file unless they account for counter metadata objects. The values are hardware-wide assumptions for Goldmont core PMUs and should not be copied to related microarchitectures without checking their counter inventory.

## Test/build signals

Structural validation should parse the JSON and confirm a single object with `Unit: core`, `CountersNumFixed: 3`, and `CountersNumGeneric: 4`. Build validation is successful PMU table generation without treating the object as a normal event alias. Runtime signals are indirect: perf should expose Goldmont events normally and event grouping behavior should be consistent with four generic programmable counters plus fixed counters.
