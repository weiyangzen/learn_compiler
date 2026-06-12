# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-cache.json

## Purpose

This file is a perf PMU event-description table for Intel IvyTown x86 uncore cache-related monitoring. It contributes named events for the `ivytown` model under `tools/perf/pmu-events/arch/x86`, covering last-level cache, ring traffic, request queues, tracker occupancy, home-agent directory activity, snoop responses, and memory-controller-facing home-agent traffic.

The file is data, not executable code. Its purpose is to let perf expose human-readable event aliases such as `UNC_C_LLC_LOOKUP.DATA_READ`, `UNC_C_TOR_OCCUPANCY.ALL`, `UNC_H_DIRECTORY_LOOKUP.ANY`, and `UNC_H_SNOOP_RESP.RSPIHITI` instead of requiring users to type raw event/umask encodings.

## Important APIs and Data Structures

The top-level structure is a JSON array of event objects. This file currently contains 349 event entries.

Important fields used by perf's PMU event generator:

- `EventName`: stable perf alias name. Names are grouped by hardware block and base event, with suffixes after `.` for subevents and filters.
- `EventCode`: raw event selector value, normally hexadecimal. Two clock-style entries do not carry `EventCode`.
- `UMask`: unit mask for the subevent or filter. Eighteen entries do not carry `UMask`, mostly clock, occupancy, or accumulator-style events.
- `BriefDescription`: short event summary shown in listings.
- `PublicDescription`: longer explanation used as the long description. Twenty-two entries omit it.
- `Counter`: comma-separated counter indexes on which the event is valid.
- `Unit`: uncore PMU unit name. This file has 157 `CBOX` events and 192 `HA` events.
- `PerPkg`: package aggregation marker. Every entry in this file has `"PerPkg": "1"`.

The file does not declare C structs directly. During the perf build, `pmu-events/jevents.py` loads these dictionaries into `JsonEvent` objects, converts JSON naming conventions to compact generated C fields, and emits generated PMU event tables into `pmu-events.c`.

## Control Flow

There is no runtime control flow inside this file. The relevant data flow is build-time generation:

1. The perf build discovers JSON inputs below `pmu-events/arch`, including this IvyTown file when x86 PMU events are generated.
2. `pmu-events/jevents.py` parses the file with Python's JSON loader using `JsonEvent` as the object hook.
3. Each event object is normalized into perf's internal event representation. For example, JSON `Unit` values become PMU names; `CBOX` maps to `uncore_cbox`, while `HA` falls through to the generic uncore mapping and becomes `uncore_ha`.
4. The generator assigns the topic from the JSON filename, so `uncore-cache.json` appears as an uncore cache topic in generated listings.
5. Generated C tables are compiled into perf and later queried by PMU lookup APIs, perf-list output, metric parsing, and event alias resolution.

Within the data itself, the control-like structure is expressed through naming and masks:

- `UNC_C_*` entries cover cache-box events, including LLC lookups/victims, TOR inserts/occupancy, ring usage, queue retries, and CBOX request/response traffic.
- `UNC_H_*` entries cover home-agent events, including directory lookups/updates, snoop responses, TAD requests, QPI/IMC-facing queues, bypasses, and conflict cycles.
- Counter constraints split events across `0`, `0,1`, `0,1,2,3`, `1,2,3`, and `2,3`, which matters when perf schedules multiple uncore events together.

## Dependencies

Direct dependencies are schema and generator expectations in the perf PMU event pipeline:

- `sources/linux/tools/perf/pmu-events/jevents.py` expects event JSON files to be arrays of event dictionaries and recognizes fields such as `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, and `PerPkg`.
- `sources/linux/tools/perf/pmu-events/Build` discovers JSON and CSV files under `pmu-events/arch` and uses `jevents.py` to generate `pmu-events.c`.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` links x86 CPU identifiers to model directories such as `ivytown`, making this table reachable for the matching CPU model.
- The generated output depends on Python JSON parsing, so this file must remain valid JSON with correct quoting, commas, and top-level array syntax.

The event encodings also depend on IvyTown uncore PMU hardware behavior: counter availability, CBOX and HA unit names, event selector values, unit masks, and package-level aggregation are meaningful only if they match the processor's PMU specification.

## Integration Points

The primary integration point is perf's generated PMU event table. After generation, these events become available through the same APIs and user-facing commands as other perf PMU aliases.

Key integration surfaces:

- `perf list` can show the generated event aliases and descriptions under the uncore cache topic.
- `perf stat -e <alias>` can resolve aliases from this file to raw uncore PMU encodings when run on matching IvyTown systems with the corresponding uncore PMUs.
- PMU lookup functions generated by `jevents.py`, such as table iteration and event finding helpers, can return these events to parser and listing code.
- Perf tests under `tools/perf/tests/pmu-events.c` exercise generated PMU event table sanity, alias lookup, and PMU event parsing behavior.

The `Unit` field is especially important at integration time. `CBOX` maps explicitly to `uncore_cbox`; `HA` becomes `uncore_ha` through the generic `uncore_<lowercase unit>` rule. If those names do not match the kernel-exposed PMU names on the target system, aliases will not attach to the intended PMU.

## Risks

- Incorrect `EventCode` or `UMask` values silently produce wrong measurements while still parsing and building successfully.
- Counter constraints are scheduling constraints. If a `Counter` field is too broad, perf may schedule an event on an invalid counter; if too narrow, valid combinations may be rejected.
- Several ring events rely on nuanced clockwise, counterclockwise, up/down, virtual-ring, and even/odd polarity descriptions. Small copy or mask mistakes can invert the meaning of a measurement.
- `PublicDescription` entries contain semicolon-joined inherited descriptions and subevent explanations. These are useful for perf-list output but can be hard to audit, and formatting errors may reduce user clarity.
- `EventCode` capitalization is mixed, for example `0x1B` and `0x1b`. JSON parsing accepts both as strings, and perf canonicalization should handle numeric values, but reviewers should avoid treating string form as semantic.
- Some entries intentionally omit `EventCode`, `UMask`, or `PublicDescription`. Schema consumers must tolerate optional fields, and audits should distinguish intentional omissions from incomplete records.
- The file name suggests cache events, but the content spans both `CBOX` and `HA`; tool or documentation changes that assume only CBOX coverage would be incomplete.

## Test and Build Signals

Observed local validation signals:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-cache.json` reports 349 entries.
- JSON parsing succeeds with `jq`, confirming valid JSON syntax.
- No duplicate `EventName` values were found by sorting and checking duplicates.
- All entries have `PerPkg` set to `"1"`.
- Unit distribution is 157 `CBOX` entries and 192 `HA` entries.
- Optional-field counts are visible: 2 entries without `EventCode`, 18 without `UMask`, and 22 without `PublicDescription`.

Relevant build/test signals from the perf tree:

- `sources/linux/tools/perf/pmu-events/Build` treats JSON files under `pmu-events/arch` as dependencies for generated `pmu-events.c`.
- The same build file runs `jevents.py` to generate PMU event C tables and includes checks for generated empty PMU event output.
- `sources/linux/tools/perf/tests/pmu-events.c` contains the `PMU JSON event tests` suite, including PMU event table sanity, alias, and parsing tests.
- Practical validation after editing this file should include JSON syntax validation, perf PMU event generation for x86, and the PMU JSON event tests where the local build environment supports building perf.
