# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/counter.json

## Purpose

This file records Sierra Forest PMU counter inventory metadata for Linux `perf`. It does not define individual events; instead, it tells perf how many fixed and generic counters exist for core and uncore PMU units such as `core`, `CHA`, `IMC`, `IIO`, `UPI`, `PCU`, `CXLDP`, and related bridge/cache units.

## Important APIs/data structures

The top-level structure is an array of 15 unit objects. Each object has `Unit`, `CountersNumGeneric`, and `CountersNumFixed`. The `core` entry reports eight generic and four fixed counters, while uncore unit entries report their per-unit programmable and fixed counter counts. This metadata is consumed alongside event files that refer to the same unit names.

## Control flow

The file is declarative and has no code path of its own. Perf tooling parses it as architecture metadata, associates counter capacity with PMU units, and uses the data when presenting or validating events for Sierra Forest. Runtime event scheduling and multiplexing decisions are still performed by perf and the kernel.

## Dependencies

The metadata depends on the Sierra Forest PMU topology and on consistent unit names across the surrounding event JSON files. It also depends on perf's parser recognizing counter inventory files as distinct from event arrays. Incorrect counts can mislead tooling about what can be scheduled simultaneously.

## Integration points

This file integrates with the rest of the Sierra Forest pmu-events directory by describing counter capacity for the units that event tables target. It is relevant to `perf list` metadata, event scheduling expectations, and diagnostics for workloads that request multiple events from the same PMU unit.

## Risks

The main risk is drift between this inventory and the kernel PMU driver or hardware stepping. If `CountersNumGeneric` or `CountersNumFixed` is wrong, users may get confusing multiplexing behavior or inaccurate expectations about simultaneous measurement. Unit-name drift would also disconnect this metadata from event files.

## Test/build signals

Useful build signals are JSON validity and successful pmu-events processing without treating this file as a normal event table. Runtime signals include matching counter counts in perf's PMU discovery output and sensible multiplexing behavior when requesting more events than a unit can count directly.
