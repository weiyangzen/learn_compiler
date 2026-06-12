# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/uncore-cache.json

## Purpose

This JSON file is a Grand Ridge perf PMU event table for uncore cache-related monitoring. It defines 207 package-scoped event aliases for the caching and home-agent fabric, primarily the `CHA` unit with two `CHACMS` entries. The table lets perf expose readable event names such as `UNC_CHA_LLC_LOOKUP.DATA_RD`, `UNC_CHA_TOR_INSERTS.ALL`, and `UNC_CHA_TOR_OCCUPANCY.ALL` instead of requiring users to remember raw event codes, unit masks, and filter encodings.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. The common object fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and sometimes `PortMask` or `Experimental`. `EventName` is the user-facing perf alias. `EventCode` and `UMask` are the raw hardware selector values. `Counter` limits placement to counters `0,1,2,3`. `Unit` binds the alias to `CHA` or `CHACMS`. `PerPkg: "1"` marks all entries as package-level uncore measurements rather than per-logical-CPU core events.

The most important event families are `UNC_CHA_TOR_INSERTS` with 80 variants, `UNC_CHA_TOR_OCCUPANCY` with 73 variants, `UNC_CHA_LLC_LOOKUP` with 20 variants, and `UNC_CHA_LLC_VICTIMS` with 11 variants. Smaller families cover request counts, OSB behavior, IMC write counts, distress assertions, receive queue inserts/occupancy, and clockticks.

## Control Flow

There is no executable control flow inside the file. At build or runtime, perf event-table tooling reads the JSON array, validates each object, and turns each event object into a PMU alias. Runtime control is data-driven: when a user requests an alias, perf maps the name to the matching unit, event code, mask fields, and counter constraints.

The naming convention creates a hierarchy. The part before the dot identifies the base hardware event, and suffixes such as `LOCAL_DMND_DATA_RD`, `IA_CRD`, `MISS_OPCODE`, or `NID_EVICTION` select a transaction class, source, state, or filter preset.

## Dependencies

The table depends on the perf PMU event JSON schema used under `tools/perf/pmu-events`. It also depends on Grand Ridge hardware exposing compatible `CHA` and `CHACMS` uncore PMUs, four programmable counters per unit, and package-level uncore event routing. Several entries depend on nontrivial filter semantics encoded into large `UMask` values, especially the LLC lookup family whose descriptions mention FMESI-state selection and cache lookup filters.

## Integration Points

Perf integrates this file as part of the Grand Ridge x86 PMU event catalog. Event aliases are expected to be discoverable through perf event listing and usable in commands that program uncore CHA counters. This file also complements other Grand Ridge uncore files in the same directory: memory-controller events can correlate with CHA-to-IMC writes, interconnect events can correlate with CHA traffic movement, and I/O events can distinguish requests arriving from IIO rather than cache/home-agent paths.

## Risks

The main risk is semantic miscounting because many aliases encode dense masks rather than simple one-bit event selections. The `UNC_CHA_LLC_LOOKUP` descriptions explicitly warn that some filters require mask bit 0 and a state selection, otherwise the event can count nothing. TOR inserts and occupancy variants are numerous and easy to confuse because suffixes differ by source, opcode, local/remote scope, or response category. The 65 `Experimental` entries may have weaker stability expectations or less validation than standard entries. All events are package-scoped, so users must avoid interpreting raw counts as per-core measurements without normalizing by topology and sample duration.

## Test/Build Signals

The source is valid JSON and contains a single top-level array. Basic validation can parse it with `jq`. Useful build signals are successful perf PMU event-table generation, no duplicate or malformed `EventName` aliases, and preservation of required selector fields for all entries. Runtime smoke signals include `perf list` showing the `UNC_CHA_*` and `UNC_CHACMS_*` aliases on Grand Ridge systems and simple counting runs accepting those aliases without PMU encoding errors.
