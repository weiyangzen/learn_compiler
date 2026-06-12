# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/counter.json

## Purpose

This file declares the PMU counter inventory for the Westmere-EX core PMU. It tells perf's pmu-events tooling that the CPU model has four fixed counters and four generic programmable counters for the `core` unit.

## Important APIs/Data Structures

The file is a JSON array with one object:

- `Unit`: set to `core`, identifying the PMU unit described.
- `CountersNumFixed`: set to `4`, declaring fixed-function counter count.
- `CountersNumGeneric`: set to `4`, declaring programmable counter count.

This is not an API in the callable-code sense; it is schema data consumed by perf's PMU event-table generation and scheduling logic.

## Control Flow

There is no internal control flow. The consumer reads the single object and uses the counter counts as metadata while exposing and scheduling Westmere-EX events.

## Dependencies

The file depends on the pmu-events counter metadata schema and on the Westmere-EX hardware model. It is meaningful in combination with the event files in the same architecture/model directory, whose `Counter` fields reference programmable counter indices.

## Integration Points

The record integrates with generated perf PMU tables and affects event scheduling feasibility. It provides the global counter context for event files such as `cache.json`, `pipeline.json`, and `memory.json`, where individual records may restrict events to counters like `0,1`, `0,1,2,3`, or a single offcore-capable counter.

## Risks

Incorrect counter counts would mislead perf about event availability. Overstating generic counters can make impossible event groups appear schedulable; understating them can unnecessarily reject valid event groups. The file is tiny, so the main maintenance risk is silent schema drift if the generator expects different field names.

## Test/Build Signals

Validation should include JSON parsing and pmu-events generator execution. A useful semantic check is that every per-event `Counter` reference in the Westmere-EX directory is compatible with four generic counters and that fixed-counter assumptions in generated output match this metadata.
