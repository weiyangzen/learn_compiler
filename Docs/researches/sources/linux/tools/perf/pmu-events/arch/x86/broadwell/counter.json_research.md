# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/counter.json

## Purpose

This JSON file declares the available Broadwell PMU counter resources for perf's event generation layer. It does not define events or metrics; it describes how many fixed and generic counters exist for each listed PMU unit.

## Important APIs/Data Structures

The file is a top-level array with four unit records. Each record has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The declared units are `core` with 3 fixed and 4 generic counters, `CBOX` with 0 fixed and 2 generic counters, `ARB` with 0 fixed and 2 generic counters, and `cbox_0` with 1 fixed and 0 generic counters. The values are a mix of string and numeric JSON values, so consumers must tolerate both representations or normalize them during ingestion.

## Control Flow

The file has no procedural control flow. Perf's build-time or runtime PMU metadata loader reads these records and uses them as capacity constraints while validating and scheduling events for each unit.

In operational terms, event selection starts from an event or metric, resolves the unit and event constraints, and then checks whether enough counters exist to schedule the chosen group. The `core` declaration directly affects the raw events in the Broadwell core event JSON files, while `CBOX`, `ARB`, and `cbox_0` describe uncore-style units that may be referenced by other Broadwell PMU metadata outside this five-file subset.

## Dependencies

This file depends on perf's PMU event schema recognizing `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. It also depends on Broadwell hardware topology: the numbers are meaningful only for the intended CPU model and PMU units.

The event files depend on these declarations indirectly. Events in `cache.json`, `floating-point.json`, and `frontend.json` often specify `Counter` constraints such as `0,1,2,3` or a single counter. Those constraints are only meaningful when combined with the generic counter count declared here.

## Integration Points

The primary integration point is perf event scheduling. The `core` entry tells perf that Broadwell has four generic programmable core counters and three fixed counters, shaping whether event groups can run together without multiplexing.

The uncore unit entries integrate with PMU unit discovery and generated event tables for CBOX and ARB event definitions. Even though this work item's other files are core-oriented, these declarations are part of the same architecture directory and help keep unit capacity metadata close to the event metadata.

## Risks

The mixed numeric/string typing is a small schema risk. If a stricter consumer expects only strings or only numbers, `cbox_0` could behave differently from the other entries.

Incorrect counter counts would have broad effects: perf could either reject valid groups, allow invalid groups, or underestimate multiplexing. The short file also lacks descriptions or model guards, so its correctness depends on directory placement and the surrounding CPU map.

## Test/Build Signals

Basic validation is JSON parseability and the presence of exactly four unit records. A useful schema validation is confirming that each record has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`, and that counter counts can be parsed as integers.

Build and runtime signals include successful perf PMU event table generation and correct scheduling behavior for Broadwell core groups that use up to four generic counters. Failures would appear as generated-table errors, unit lookup failures, or unexpected perf stat multiplexing and scheduling errors for valid event groups.
