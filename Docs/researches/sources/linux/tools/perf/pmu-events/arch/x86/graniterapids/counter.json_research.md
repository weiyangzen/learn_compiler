# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/counter.json

## Purpose

This JSON file provides Granite Rapids PMU counter-capacity metadata for perf. It contains 16 unit records, not event aliases. Each record declares how many fixed and generic counters are available for a PMU unit such as `core`, `CHA`, `IMC`, `IIO`, `UPI`, `PCU`, `CHACMS`, and several CXL or bridge-facing units.

## Important APIs/Data Structures

The file is a top-level JSON array of counter metadata objects. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. Unlike event files, there is no `EventName`, `EventCode`, `UMask`, or description field. The `core` unit declares 4 fixed counters and 8 generic counters. Most uncore units declare 0 fixed counters and 4 generic counters, while `UBOX` declares 2 generic counters and `CXLCM` declares 8 generic counters.

The file includes both string and numeric values for `CountersNumGeneric`: some entries use `"4"` while CXL-related and bridge-related entries use numeric `4` or `8`. Consumers should therefore parse these values as numeric capacity metadata rather than depending on a single JSON scalar type.

## Control Flow

There is no executable control flow. Perf metadata processing reads this array to learn available counter slots per PMU unit. Runtime scheduling and validation can use these counts to decide whether an event group fits on a PMU and how many simultaneous generic or fixed events can be programmed.

## Dependencies

The file depends on perf's PMU event-table tooling recognizing counter metadata records as distinct from event alias records. It also depends on Granite Rapids PMU unit names matching the units used by event files in the same architecture directory, including core, cache/home-agent, memory-controller, I/O, interconnect, CXL, UPI, UBOX, PCU, and MDF units.

## Integration Points

This file integrates with Granite Rapids event files by describing placement capacity. Event aliases in files such as cache or floating-point use the core PMU capacity, while uncore event files would rely on unit-specific generic counter counts. The metadata is important for perf event grouping: a group requesting more events than a unit's declared capacity should fail or be multiplexed rather than silently assuming unlimited counters.

## Risks

The file is schema-adjacent to event JSON but lacks `EventName`; tools that assume every PMU JSON object is an event alias will fail or misclassify all 16 records. Mixed string and numeric counter-count values are another risk for strict parsers. Incorrect counter counts can lead to bad scheduling decisions, unexpected multiplexing, or rejected event groups on Granite Rapids systems.

## Test/Build Signals

The file parses as valid JSON and contains 16 records. Build validation should confirm that counter metadata files are accepted without event fields and that string and numeric counter counts normalize correctly. Runtime signals include perf respecting the declared counter limits for core and uncore units when users request event groups on Granite Rapids.
