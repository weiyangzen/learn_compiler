# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/counter.json

## Purpose

This file declares the number of fixed and generic counters available for Skylake PMU units. It gives perf capacity metadata rather than event encodings.

## Important APIs/data structures

The file is a JSON array of four unit objects. Each object uses `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The units listed are `core`, `CBOX`, `ARB`, and `cbox_0`. The `core` unit declares 3 fixed counters and 4 generic counters; `CBOX` and `ARB` declare 2 generic counters; `cbox_0` declares 1 fixed counter and no generic counters.

## Control flow

There is no executable control flow. Perf consumes the records as capability metadata during PMU event-table generation or lookup, then uses the counter counts when reasoning about valid scheduling and constraints for events in the same Skylake platform description.

## Dependencies

The file depends on perf's counter metadata schema for PMU event directories. It is coupled to the Skylake event files that specify `Counter` constraints, because those event records assume the counter inventory declared here.

## Integration points

The main integration point is the perf PMU event infrastructure under `tools/perf/pmu-events`. Event files such as `cache.json`, `frontend.json`, `memory.json`, and `pipeline.json` use counter selectors like `0,1,2,3`; this file provides the high-level count of available fixed and generic counters for the relevant unit names.

## Risks

The values mix JSON strings and one numeric value (`CountersNumFixed` for `cbox_0` is numeric while most counts are strings). Consumers should already tolerate this pattern, but schema tightening could expose it. Incorrect counter counts can cause perf to over- or under-estimate event schedulability and may produce confusing multiplexing behavior.

## Test/build signals

Basic signals are successful JSON parsing and successful perf PMU event generation. A targeted validation should check that every object has the three expected keys, that unit names are unique, and that numeric strings or numbers can be normalized into integer counter counts.
