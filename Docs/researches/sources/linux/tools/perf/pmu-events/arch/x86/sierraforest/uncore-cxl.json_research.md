# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cxl.json

## Purpose

This file defines the Sierra Forest uncore CXL-related PMU events for Linux `perf`. It is a compact raw-event table for B2CXL clocking and CXL controller datapath traffic, especially allocations to CXL memory-data packing and M2S data AGF structures.

The file contains 3 JSON records and is intentionally much smaller than the cache and interconnect event catalogs.

## Important APIs/Data Structures

The data structure is a JSON array of event objects using the perf PMU event schema. Fields present in this file are:

- `EventName`: perf-visible raw event name, including `UNC_B2CXL_CLOCKTICKS`, `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA`, and `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA`.
- `EventCode`: raw selector values `0x01`, `0x41`, and `0x02`.
- `UMask`: sub-event mask for the two allocation events.
- `Counter`: supported counter lists. `UNC_B2CXL_CLOCKTICKS` and the CXLDP event use counters `0,1,2,3`; the CXLCM packing-buffer event uses counters `4,5,6,7`.
- `Unit`: PMU block, covering `B2CXL`, `CXLCM`, and `CXLDP`.
- `PerPkg`: package-scoped collection indicator.
- `PortMask`: present only on the B2CXL clockticks event.
- `BriefDescription`: short event summary.

The three records cover one clock counter and two queue/allocation style counters, rather than bandwidth formulas. Any bandwidth or utilization view must be built by external metric expressions or user calculations.

## Control Flow

There is no control flow in the file. Perf's data-driven path is:

1. Load the CXL event records as part of the Sierra Forest PMU event database.
2. Register each `EventName` under its `Unit`.
3. Encode the event using `EventCode`, optional `UMask`, counter constraints, and optional `PortMask`.
4. Schedule the event on the package-scoped uncore CXL PMU when requested directly or by a derived metric.

The different `Counter` ranges are important for scheduling: the CXLCM event is constrained to counters `4,5,6,7`, while the B2CXL and CXLDP events use `0,1,2,3`.

## Dependencies

This file depends on perf support for the Sierra Forest uncore CXL PMU units `B2CXL`, `CXLCM`, and `CXLDP`. It also depends on the hardware exposing the documented CXL blocks and package-level counters.

No local metric in this specific file composes these events. Higher-level integration would come from perf users, platform-specific metrics, or adjacent Sierra Forest event files that combine CXL traffic with memory, cache, and interconnect signals.

## Integration Points

The CXL events integrate with perf's raw event listing and collection path. They complement the broader Sierra Forest uncore event set by exposing CXL path activity alongside CHA cache events, B2CMI/UPI interconnect events, memory-controller events, and I/O events.

The `Unit` split is the main integration contract: `B2CXL` supplies clockticks, `CXLCM` supplies receive-side memory-data packing-buffer inserts, and `CXLDP` supplies transmit-side M2S data AGF inserts. This lets perf route the event to the correct uncore PMU instance and lets users correlate CXL datapath pressure with package-level activity elsewhere.

## Risks

The small event set limits observability. It exposes allocations and clockticks but not a complete CXL bandwidth, latency, or error model. Users may need additional files or manual formulas to interpret counts meaningfully.

Counter constraints are a practical risk because one event uses counters `4,5,6,7` while the others use `0,1,2,3`; scheduling assumptions copied from other uncore files could fail. Another risk is platform availability: systems without enabled or exposed CXL units may list or resolve events differently than systems with the full hardware path.

Because there are no `PublicDescription` or `Experimental` fields here, downstream documentation has only terse descriptions to work from.

## Test/Build Signals

The file is valid JSON with 3 records. The observed schema keys are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PortMask`, `UMask`, and `Unit`.

Build validation should confirm that pmu-events generation accepts all three unit names and counter ranges. Runtime validation should use `perf list` or direct `perf stat` collection for `UNC_B2CXL_CLOCKTICKS`, `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA`, and `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA` on Sierra Forest hardware with CXL support.
