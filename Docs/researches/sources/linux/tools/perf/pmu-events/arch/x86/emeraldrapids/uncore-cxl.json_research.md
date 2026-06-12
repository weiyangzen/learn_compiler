# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cxl.json

## Purpose

This file is the Emerald Rapids uncore CXL PMU event topic table used by Linux perf's PMU event generation pipeline. It gives symbolic names, event select values, unit masks, counter constraints, scope, and brief user-facing descriptions for CXL-related uncore counters so perf users can request events by name instead of raw event encodings.

The table contains 56 event objects. Most entries describe the `CXLCM` unit, covering CXL cache/memory link-manager clock ticks, receive-side flit accounting, receive-side miscellaneous protocol activity, receive-side allocation and packing-buffer occupancy, and transmit-side flit and packing-buffer allocations. A smaller group describes the `CXLDP` unit, covering datapath clock ticks and transmit-side AGF inserts for U2C and M2S traffic.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Each dictionary follows the perf PMU event schema consumed by `tools/perf/pmu-events/jevents.py`:

- `EventName`: stable symbolic event alias exposed through perf, for example `UNC_CXLCM_RxC_FLITS.VALID` or `UNC_CXLDP_TxC_AGF_INSERTS.U2C_REQ`.
- `EventCode`: raw event-select value, represented as a hex string.
- `UMask`: unit-mask selector, represented as a hex string. Sibling events commonly share an `EventCode` and vary only by `UMask`.
- `Counter`: comma-separated hardware counter indexes allowed for the event. `CXLCM` transmit-side events use counters `0,1,2,3`, receive-side events use `4,5,6,7`, and `UNC_CXLCM_CLOCKTICKS` can use all eight counters. `CXLDP` events use counters `0,1,2,3`.
- `Unit`: perf PMU unit name, either `CXLCM` or `CXLDP`.
- `PerPkg`: set to `"1"` for every entry, indicating package-scoped uncore events.
- `Experimental`: set to `"1"` on all non-clock CXL events, signaling provisional or less-stable event definitions to perf tooling and users.
- `BriefDescription`: concise text used in generated event metadata and perf list/help output.

The event families are organized by common prefixes:

- `UNC_CXLCM_CLOCKTICKS`: link-manager low-frequency clock ticks.
- `UNC_CXLCM_RxC_AGF_INSERTS`: receive-channel AGF allocation counters for cache and memory request/response/data lanes.
- `UNC_CXLCM_RxC_FLITS`: receive-channel flit classification counters such as valid flits, protocol/control/headerless flits, header attribute bits, and valid messages.
- `UNC_CXLCM_RxC_MISC`: receive-channel CRC error, init, LLCRD, and retry counters.
- `UNC_CXLCM_RxC_PACK_BUF_FULL`, `UNC_CXLCM_RxC_PACK_BUF_INSERTS`, and `UNC_CXLCM_RxC_PACK_BUF_NE`: receive-channel packing-buffer fullness, insert, and non-empty-cycle counters.
- `UNC_CXLCM_TxC_FLITS` and `UNC_CXLCM_TxC_PACK_BUF_INSERTS`: transmit-channel flit and packing-buffer allocation counters.
- `UNC_CXLDP_CLOCKTICKS` and `UNC_CXLDP_TxC_AGF_INSERTS`: datapath clock and AGF allocation counters for U2C/M2S directions.

## Control Flow

There is no executable control flow in the JSON file itself. The effective control flow is data-driven through the perf build:

1. The perf PMU-events build discovers `.json` files under `tools/perf/pmu-events/arch`.
2. For an x86 or all-architecture build, `Build` includes this Emerald Rapids topic file in the JSON input set.
3. `jevents.py` parses the JSON array, validates and normalizes each event object, and emits generated C metadata into `pmu-events.c`.
4. The generated `pmu-events.c` is compiled into `pmu-events.o` and linked into perf through `libperf.a`.
5. At runtime, perf maps the current CPU model to its event tables via the x86 mapfile machinery. When Emerald Rapids is selected, these CXL event aliases become available for commands such as `perf list` and `perf stat -e <event>`.

## Dependencies

The direct dependency is perf's PMU event JSON schema and generator pipeline. The file depends on the event-field names recognized by `jevents.py` and the build rules that copy or read JSON inputs before generating `pmu-events.c`.

It also depends on the x86 PMU-events directory layout. Because it resides under `arch/x86/emeraldrapids`, it is associated with Emerald Rapids CPU model mapping rather than being a generic CXL event set. The semantic dependency is Intel uncore CXL PMU documentation or hardware definitions: the raw `EventCode`, `UMask`, `Counter`, and `Unit` values must match the Emerald Rapids uncore CXL hardware.

The event names and units implicitly depend on kernel/perf PMU naming conventions for uncore units. If runtime PMU names or aliases diverge from `CXLCM` and `CXLDP`, aliases may be generated but fail to bind usefully to real PMUs.

## Integration Points

The primary integration point is the `tools/perf/pmu-events` generated event table. `README` documents that JSON topic files are compiled by `jevents` into `pmu-events.c`, then linked into perf. The `Build` rules show that JSON and CSV files are inputs to this generation step, with additional tests around metric parsing and empty-event output consistency.

Runtime integration occurs through perf's event alias resolution. These entries provide package-scoped aliases for Emerald Rapids uncore CXL PMUs. The `Counter` constraints are important integration data because the perf scheduler must avoid placing events on incompatible hardware counter slots.

The file also integrates with architecture model selection through `arch/x86/mapfile.csv`. This report did not inspect or edit that mapfile because the requested source subset contains only this JSON file, but the generated event table is only useful when the model mapping points Emerald Rapids CPUs at this directory.

## Risks

The highest-risk fields are raw encodings and counter masks. A wrong `EventCode`, `UMask`, or `Counter` list can silently count the wrong hardware condition, fail scheduling, or make multiplexed measurements misleading. This is especially relevant because all non-clock entries are marked `Experimental`.

Several descriptions appear terse or potentially inconsistent with their event names. For example, some AGF and packing-buffer descriptions use `Rxx` or describe a cache request/response lane in wording that does not obviously match the suffix. These may be inherited from vendor material, but ambiguous text affects `perf list` usability and can lead users to choose the wrong alias.

The receive and transmit counter partitions are asymmetric: receive-side `CXLCM` events generally require counters `4,5,6,7`, while transmit-side `CXLCM` events use `0,1,2,3`. Any future edits that copy entries across families without preserving these constraints could create invalid event scheduling metadata.

Because this file is data consumed by generated C output, schema errors are build-time failures while semantic hardware errors are often only detectable on matching Emerald Rapids systems with CXL PMUs present.

## Test and Build Signals

The file parses successfully as JSON with `python3 -m json.tool`. It contains 56 entries across 560 lines, with 49 `CXLCM` events and 7 `CXLDP` events. All entries have `PerPkg` set to `"1"`, and all non-clock events carry `Experimental: "1"`.

Relevant build signals are the perf PMU-events generation targets in `sources/linux/tools/perf/pmu-events/Build`. A normal perf build with `JEVENTS_ARCH=x86` or `JEVENTS_ARCH=all` treats this JSON as an input to `jevents.py`; a successful build indicates the schema is acceptable and generated `pmu-events.c` compiled. `NO_JEVENTS=1` bypasses these JSON inputs by copying `empty-pmu-events.c`, so that mode does not validate this file.

Useful focused validation for this file is:

```sh
python3 -m json.tool sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cxl.json >/dev/null
```

Broader validation requires running the perf build or the PMU-events generation path so `jevents.py` consumes the x86 JSON set. Hardware-level validation requires an Emerald Rapids system exposing the relevant CXL uncore PMUs and checking that `perf list` shows these aliases and `perf stat` can schedule representative `CXLCM` and `CXLDP` events on the documented counter sets.
