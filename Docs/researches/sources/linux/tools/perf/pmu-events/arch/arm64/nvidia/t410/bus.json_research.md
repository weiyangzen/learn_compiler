# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/bus.json

## Purpose
`bus.json` defines 10 NVIDIA T410 perf PMU table entries for bus and interconnect transaction counters. In this file the entry mix is 4 architectural aliases, 6 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `EventCode`, `EventName`, `PublicDescription`. Important names from the start of the table are:

- `BUS_ACCESS` uses architectural standard event alias: This event counts the number of data-beat accesses between the CPU and the external bus. This count includes accesses due to read, write, and snoop. Each beat of data is counted individua....
- `BUS_CYCLES` uses architectural standard event alias: This event counts bus cycles in the CPU. Bus cycles represent a clock cycle in which a transaction could be sent or received on the interface from the CPU to the external bus. Since that....
- `BUS_ACCESS_RD` uses architectural standard event alias: This event counts memory Read transactions seen on the external bus. Each beat of data is counted individually..
- `BUS_ACCESS_WR` uses architectural standard event alias: This event counts memory Write transactions seen on the external bus. Each beat of data is counted individually..
- `BUS_REQUEST_REQ` uses event code `0x0154`: Bus request, request..
- `BUS_REQUEST_RETRY` uses event code `0x0155`: Bus request, retry..

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ArchStdEvent` forward a standard ARM event name into this model-specific catalog, sometimes adding a local description. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on ARM architectural standard event names from the PMU event namespace; implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for NVIDIA T410. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
