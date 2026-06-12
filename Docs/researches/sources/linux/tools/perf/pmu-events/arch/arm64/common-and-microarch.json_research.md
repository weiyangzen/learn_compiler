# Research: sources/linux/tools/perf/pmu-events/arch/arm64/common-and-microarch.json

## Purpose
This source file is a perf PMU event-table fragment for the Arm64 perf PMU. It documents common Arm architectural events plus microarchitecture extensions and contributes 369 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `SW_INCR`, `L1I_CACHE_REFILL`, `L1I_TLB_REFILL`, `L1D_CACHE_REFILL`, `L1D_CACHE`, `L1D_TLB_REFILL`, `LD_RETIRED`, `ST_RETIRED`, `INST_RETIRED`, `EXC_TAKEN`, `EXC_RETURN`, `CID_WRITE_RETIRED`, `PC_WRITE_RETIRED`, `BR_IMMED_RETIRED`, and 355 more.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`.
- Raw event records pair `EventName` with `EventCode`; representative mappings include `SW_INCR=0x00`, `L1I_CACHE_REFILL=0x01`, `L1I_TLB_REFILL=0x02`, `L1D_CACHE_REFILL=0x03`, `L1D_CACHE=0x04`, `L1D_TLB_REFILL=0x05`, `LD_RETIRED=0x06`, `ST_RETIRED=0x07`, `INST_RETIRED=0x08`, `EXC_TAKEN=0x09`, `EXC_RETURN=0x0a`, `CID_WRITE_RETIRED=0x0b`, and 357 more.

## Control Flow
There is no executable control flow in this JSON file. The effective flow is data driven: perf tooling parses the array, validates object fields, resolves any architectural aliases, and emits event or metric records into the generated PMU lookup tables.
For raw event entries, runtime control continues when a user selects the `EventName`; perf maps it to the encoded event selector and asks the PMU driver to program a counter.

## Dependencies
- perf pmu-events JSON ingestion expects the top-level array of event/metric objects.
- Raw events depend on PMU driver support for the listed `EventCode` values and perf name resolution for `EventName`.

## Integration Points
This file supplies canonical Arm64 event names used by microarchitecture-specific tables through `ArchStdEvent`. It is a central integration point because architecture folders can reference these names instead of duplicating full code/description records.

## Risks
- Raw `EventCode` values and `EventName` strings must match the PMU driver encoding; duplicate names or wrong hex values silently produce misleading counts.

## Test/Build Signals
- JSON parse success is the first signal; this file loaded as a top-level array during this research pass.
- A perf pmu-events build should regenerate the event database without schema errors, unknown architectural aliases, duplicate names, or unresolved metric inputs.
- Runtime smoke testing should include `perf list` visibility for the named events and a small `perf stat -e` run on matching hardware or a test environment that exposes the PMU.
