# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/counter.json

## Purpose

`counter.json` declares the fixed and programmable counter capacity for Ice Lake Xeon PMU units. Perf uses this metadata with the event catalogs to understand how many events each core or uncore unit can count without multiplexing.

## Important APIs and Data Structures

- The file is a JSON array of 11 PMU-unit capacity records.
- Each record contains `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.
- The `core` unit declares 4 fixed counters and 8 generic programmable counters.
- Uncore units include `CHA`, `IIO`, `IRP`, `iMC`, `M2M`, `UPI`, `M2PCIe`, `M3UPI`, `PCU`, and `UBOX`.
- `iMC` and `UBOX` each declare 1 fixed counter; the other listed uncore units declare 0 fixed counters.
- Generic counter counts are 4 for `CHA`, `IIO`, `iMC`, `M2M`, `UPI`, `M2PCIe`, `M3UPI`, and `PCU`, and 2 for `IRP` and `UBOX`.

## Control Flow

There is no executable control flow. Perf's PMU event generation parses this file as capacity metadata and associates each `Unit` with a fixed-counter and generic-counter count. Runtime event scheduling then uses the generated metadata, together with per-event counter restrictions, to decide whether requested event groups are feasible or need multiplexing.

## Dependencies

The unit names must match the Ice Lake Xeon core and uncore PMU unit names used by the neighboring event files. The counts depend on Ice Lake Xeon hardware and kernel PMU driver exposure. Event tables such as `cache.json`, frontend and floating-point core events, and uncore catalogs rely on this counter inventory to model scheduling capacity correctly.

## Integration Points

This file integrates with perf's generated PMU event database rather than with user-visible metrics directly. It matters whenever users request event groups through `perf stat`, when metric groups combine many events from one unit, or when uncore metrics require simultaneous `CHA`, `IIO`, `iMC`, `UPI`, `PCU`, or `UBOX` measurements. The `core` capacity is also relevant to events in this work item because the Ice Lake Xeon cache, floating-point, and frontend files often list explicit counter subsets.

## Risks

Incorrect counts can make perf schedule impossible groups, force unnecessary multiplexing, or misrepresent metric fidelity. Unit-name drift would disconnect this metadata from affected PMU event catalogs. Mixed numeric representation is also worth watching: several counts are strings while some fixed counts are numeric JSON values, so consumers must tolerate both forms as the surrounding perf tooling does.

## Test and Build Signals

Build signals include valid JSON and successful perf PMU table generation that includes Ice Lake Xeon counter metadata. Runtime signals include realistic grouping behavior on Ice Lake Xeon hardware: 4 fixed and 8 programmable core counters, 4 generic counters for major uncore units such as `CHA`, `IIO`, `iMC`, `UPI`, and `PCU`, and 2 generic counters for `IRP` and `UBOX`. Counter-heavy metric groups should either schedule as expected or report multiplexing in ways consistent with these capacities.
