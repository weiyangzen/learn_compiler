# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/counter.json

## Purpose

This file declares the Sandy Bridge PMU counter topology used by the adjacent event metadata. It tells consumers how many fixed and generic programmable counters are available for each PMU unit represented in the Sandy Bridge event set.

## Important APIs and Data Structures

The file is a JSON array of three unit records. Each record has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The declared units are `core`, `ARB`, and `CBOX`. `core` exposes 3 fixed counters and 4 generic counters. `ARB` exposes 1 fixed counter and 2 generic counters. `CBOX` exposes no fixed counters and 2 generic counters.

## Control Flow

There is no executable control flow. Consumers use this file as capacity metadata before or while scheduling events. Event records in the other Sandy Bridge files identify a unit implicitly by being core events or explicitly through a `Unit` field for uncore records. This counter metadata provides the hardware bounds that those event records must fit into.

## Dependencies

The `core` unit supports the main event files such as `cache.json`, `pipeline.json`, `frontend.json`, `memory.json`, `floating-point.json`, `other.json`, and `virtual-memory.json`. The `CBOX` unit supports `uncore-cache.json`, and the `ARB` unit supports `uncore-interconnect.json`. Any event-level `Counter` field is meaningful only when interpreted against these unit capacities.

## Integration Points

This file is the local bridge between event descriptions and counter scheduling constraints. It helps perf decide whether requested events can be counted together on Sandy Bridge. It is especially important for uncore files because those events use explicit `Unit` names and per-package scoping, while core files often rely on event-level `Counter` lists.

## Risks

Incorrect counter counts can cause valid events to be rejected, unsupported event combinations to be accepted, or multiplexing decisions to be wrong. The file is compact, so the main maintenance risk is not syntax but unit-name consistency: `ARB` and `CBOX` must match the `Unit` strings in the uncore JSON files exactly.

## Test and Build Signals

The file should parse as a JSON array with exactly the three unit records needed by the listed Sandy Bridge files. Validation should check that counter counts are numeric strings, that unit names match all uncore event `Unit` values, and that no event file in this group references a unit absent from this file.
