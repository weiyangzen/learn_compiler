# Research: sources/linux/tools/perf/pmu-events/arch/arm64/freescale/imx8mm/sys/ddrc.json

## Purpose
This source file is a perf PMU event-table fragment for the Freescale/NXP imx8mm system DDR PMU. It documents DDR controller raw cycle/read/write events and contributes 5 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `imx8mm_ddr.cycles`, `imx8mm_ddr.read_cycles`, `imx8mm_ddr.write_cycles`, `imx8mm_ddr.read`, `imx8mm_ddr.write`.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `BriefDescription`, `Compat`, `EventCode`, `EventName`, `Unit`.
- Raw event records pair `EventName` with `EventCode`; representative mappings include `imx8mm_ddr.cycles=0x00`, `imx8mm_ddr.read_cycles=0x2a`, `imx8mm_ddr.write_cycles=0x2b`, `imx8mm_ddr.read=0x35`, `imx8mm_ddr.write=0x38`.
- System PMU binding is expressed through `Unit`, with value(s) `imx8_ddr`.
- Platform matching is expressed through `Compat`, with value(s) `i.MX8MM`.

## Control Flow
There is no executable control flow in this JSON file. The effective flow is data driven: perf tooling parses the array, validates object fields, resolves any architectural aliases, and emits event or metric records into the generated PMU lookup tables.
For raw event entries, runtime control continues when a user selects the `EventName`; perf maps it to the encoded event selector and asks the PMU driver to program a counter.

## Dependencies
- perf pmu-events JSON ingestion expects the top-level array of event/metric objects.
- Raw events depend on PMU driver support for the listed `EventCode` values and perf name resolution for `EventName`.
- `Compat` filters restrict visibility to matching CPU, SoC, or board identifiers.

## Integration Points
Perf consumes this file as a system PMU event table under the Arm64 Freescale/NXP hierarchy. The `imx*_ddr.*` raw events and `imx*_ddr_*` metrics become `perf list` names for DDR controller analysis on matching i.MX platforms.

## Risks
- Raw `EventCode` values and `EventName` strings must match the PMU driver encoding; duplicate names or wrong hex values silently produce misleading counts.
- `Compat` gating is board/SoC-specific; a mismatch hides events from the intended platform or exposes them on unsupported systems.
- `Unit` must match the sysfs PMU name used by perf, otherwise valid metrics cannot bind to counters at runtime.
- DDR bandwidth metrics assume the documented counter width and transfer granularity; board memory type differences affect interpretation.

## Test/Build Signals
- JSON parse success is the first signal; this file loaded as a top-level array during this research pass.
- A perf pmu-events build should regenerate the event database without schema errors, unknown architectural aliases, duplicate names, or unresolved metric inputs.
- Runtime smoke testing should include `perf list` visibility for the named events and a small `perf stat -e` run on matching hardware or a test environment that exposes the PMU.
