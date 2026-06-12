# Research: sources/linux/tools/perf/pmu-events/arch/x86/clearwaterforest/counter.json

## Purpose

`counter.json` describes Clearwater Forest core PMU counter capacity rather than individual events. It tells perf metadata consumers how many generic and fixed counters the `core` PMU exposes for this model.

## Important APIs/data structures

The file is a JSON array with one object. Its fields are `Unit`, `CountersNumGeneric`, and `CountersNumFixed`. The object declares `Unit: core`, `CountersNumGeneric: 8`, and `CountersNumFixed: 4`.

Unlike the event-category files, this file has no `EventName`, `EventCode`, `UMask`, `MetricName`, or description fields. Its public data structure is a capability record for counter inventory.

## Control flow

There is no local control flow. Perf's pmu-events tooling reads this record with the rest of the Clearwater Forest model data and associates the declared counter counts with the `core` PMU. Downstream scheduling and event display code can use the counts when reasoning about how many programmable and fixed events the PMU can support.

## Dependencies

The file depends on perf's support for counter-capability JSON records and on the Clearwater Forest model map selecting this directory. The numeric values depend on the hardware PMU specification for the core PMU.

## Integration points

The integration point is metadata generation for the Clearwater Forest `core` PMU. The record complements files such as `pipeline.json`, where fixed counter names and topdown counters appear, and files such as `cache.json` and `frontend.json`, where programmable counter lists reference counters `0` through `7`.

## Risks

If the generic or fixed counter counts are wrong, perf may present inaccurate scheduling capacity or metadata for the model. Because the file is tiny, a schema mistake such as renaming `CountersNumGeneric` would remove all value from the record while still being easy to overlook in a broad event-table review. The lack of descriptions means reviewers must compare directly against hardware documentation.

## Test/build signals

The file should parse as a one-object JSON array with `Unit: core`, `CountersNumGeneric: 8`, and `CountersNumFixed: 4`. Perf pmu-events generation should accept the capability-only shape. Runtime confidence comes from comparing generated metadata and event scheduling behavior with Clearwater Forest hardware exposing eight generic counters and four fixed counters.
