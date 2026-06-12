# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/uncore-cache.json

## Purpose

This file is a Broadwell-DE x86 perf PMU event table for uncore cache and home-agent monitoring. It declares 382 JSON event records used by the Linux `perf` PMU events infrastructure to expose named hardware events for Broadwell-DE uncore units. The file is data, not executable code: each object maps a user-facing event name to hardware selection fields such as event code, unit mask, counter availability, package scope, unit name, and descriptions.

The table covers two uncore PMU units:

- `CBOX`: 162 events for CBo/cache-box activity, including LLC lookup/victim behavior, TOR activity, ring channel use, receive/transmit queue pressure, retry reasons, SBO credits, LRU state, and CBo miscellaneous signals.
- `HA`: 220 events for home-agent activity, including request classes, directory lookup/update behavior, snoop cycles/responses, tracker occupancy, IMC read/write signals, ring use, TxR/RPQ/WPQ pressure, I/O tracker signals, and HITME/OSB/direct-to-core behavior.

## Important APIs and Data Structures

The top-level structure is a JSON array of event objects. The common fields are:

- `EventName`: perf-visible event identifier such as `UNC_C_LLC_LOOKUP.ANY` or `UNC_H_REQUESTS.READS_LOCAL`.
- `BriefDescription`: short human-readable summary shown by perf event listing/help flows.
- `PublicDescription`: optional longer explanation. It often contains hardware programming caveats, filter register notes, or the meaning of a subevent.
- `EventCode`: optional hexadecimal hardware event select value. Clock tick events omit it.
- `UMask`: optional hexadecimal unit mask selecting a subevent under a shared event code.
- `Counter`: comma-separated list of usable hardware counters, for example `0,1,2,3`, `0,1,2`, `0,1`, or `0`.
- `Unit`: uncore PMU block, here `CBOX` or `HA`.
- `PerPkg`: set to `"1"` throughout the file, indicating package-scoped uncore events.

Important event families include:

- CBOX LLC events: `UNC_C_LLC_LOOKUP.*`, `UNC_C_LLC_VICTIMS.*`, `UNC_C_COUNTER0_OCCUPANCY`, and `UNC_C_QLRU.*`.
- CBOX queue and ring events: `UNC_C_TOR_INSERTS.*`, `UNC_C_TOR_OCCUPANCY.*`, `UNC_C_TxR_*`, `UNC_C_RxR_*`, `UNC_C_RING_*`, `UNC_C_SBO_*`.
- HA request and directory events: `UNC_H_REQUESTS.*`, `UNC_H_DIRECTORY_LOOKUP.*`, `UNC_H_DIRECTORY_UPDATE.*`, `UNC_H_DIRECTORY_LAT_OPT`.
- HA snoop/tracker/queue events: `UNC_H_SNOOP_*`, `UNC_H_SNP_RESP_RECV_LOCAL.*`, `UNC_H_TRACKER_*`, `UNC_H_RPQ_*`, `UNC_H_WPQ_*`.
- HA memory, ring, I/O, and HITME events: `UNC_H_IMC_READS.*`, `UNC_H_IMC_WRITES.*`, `UNC_H_RING_*`, `UNC_H_IOT_*`, `UNC_H_HITME_*`.

## Control Flow

There is no runtime control flow in this file. The effective control flow is in the consuming perf tooling:

1. The PMU event build or runtime parser reads the Broadwell-DE event JSON table.
2. Each array element is validated as an event definition and grouped by fields such as `Unit`, `EventName`, `EventCode`, and `UMask`.
3. User commands that list or select events can resolve a symbolic name to the encoded hardware event fields.
4. perf programs an available counter from the `Counter` set on the matching uncore PMU unit.
5. Optional fields such as `PublicDescription` are surfaced in event help/listing output, while `EventCode` and `UMask` drive hardware programming.

Several entries intentionally share the same `EventCode` and differ by `UMask`, creating subevents under one hardware event. Examples include `UNC_C_LLC_LOOKUP.*` under `0x34`, `UNC_C_TOR_OCCUPANCY.*` under `0x36`, and HA HITME families under `0x70` through `0x72`.

## Dependencies

The file depends on the Linux perf PMU events JSON schema and Broadwell-DE uncore hardware naming conventions. It has no imports, includes, functions, or direct code dependencies. Its practical dependencies are:

- The perf PMU event parser accepting arrays of objects with fields like `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, and `PerPkg`.
- Broadwell-DE uncore PMU support recognizing `CBOX` and `HA` unit names.
- Hardware documentation semantics for CBo, HA, LLC, TOR, ring, tracker, snoop, directory, IMC, and SBO event encodings.

The file uses optional fields consistently but not universally. Two events lack `EventCode` (`UNC_C_CLOCKTICKS` and `UNC_H_CLOCKTICKS`), 12 events lack `UMask`, and 52 events lack `PublicDescription`.

## Integration Points

This table integrates with perf's architecture-specific event database under `tools/perf/pmu-events/arch/x86/broadwellde/`. It is likely selected through the Broadwell-DE model map alongside other PMU JSON files in the same architecture directory. The declared `Unit` values bind event names to the relevant uncore PMU instance type rather than to core PMU counters.

The file is also an integration surface for:

- `perf list`, where `EventName`, `BriefDescription`, and `PublicDescription` are shown to users.
- `perf stat` and related commands, where event names are translated into PMU encodings.
- Generated perf event tables, if the build converts JSON into compiled lookup data.
- Tests or validators that check event JSON syntax, required keys, known units, and duplicate event encodings.

## Risks

- Hardware encoding mistakes are hard to detect from syntax alone. A wrong `EventCode`, `UMask`, `Counter`, or `Unit` can produce silently incorrect measurements.
- Some events have no `PublicDescription`, reducing operator guidance for specialized uncore signals.
- Clock tick entries omit `EventCode`; this is probably intentional, but consumers must support event objects without an event select code.
- Descriptions encode important constraints. For `UNC_C_LLC_LOOKUP.*`, the text warns that specific umask and state programming are required or the event can count nothing. If consumers or users ignore this, measurements can be misleading.
- Shared event-code families rely on distinct `UMask` values. Duplicate or conflicting masks in a family would not necessarily be caught without semantic validation.
- `Counter` is a string list, not a JSON array. Parsers must preserve perf's expected representation and not treat it as numeric JSON.

## Test and Build Signals

Useful signals for this file are:

- JSON syntax validation succeeds with `jq`.
- The top-level value is an array with 382 event records.
- All records contain `EventName`, `BriefDescription`, `Counter`, `Unit`, and `PerPkg`.
- Unique units are exactly `CBOX` and `HA`.
- Common schema keys observed are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- Expected optional-field gaps are present: clock tick events omit `EventCode`; some base or brief-only events omit `UMask` or `PublicDescription`.
- Build-level validation should include perf PMU event table generation for x86 Broadwell-DE and event-list smoke checks for representative names such as `UNC_C_LLC_LOOKUP.ANY`, `UNC_C_TOR_OCCUPANCY.ALL`, `UNC_H_REQUESTS.READS_LOCAL`, and `UNC_H_SNOOP_RESP.*`.
