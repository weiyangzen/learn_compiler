# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/bus.json

## Purpose
`bus.json` defines 10 Fujitsu A64FX perf PMU table entries for bus and interconnect transaction counters. In this file the entry mix is 10 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`. Important names from the start of the table are:

- `BUS_READ_TOTAL_TOFU` uses event code `0x314`: This event counts read transactions from tofu controller to measured CMG..
- `BUS_READ_TOTAL_PCI` uses event code `0x315`: This event counts read transactions from PCI controller to measured CMG..
- `BUS_READ_TOTAL_MEM` uses event code `0x316`: This event counts read transactions from measured CMG local memory to measured CMG..
- `BUS_WRITE_TOTAL_CMG0` uses event code `0x318`: This event counts write transactions from measured CMG to CMG0, if measured CMG is not CMG0..
- `BUS_WRITE_TOTAL_CMG1` uses event code `0x319`: This event counts write transactions from measured CMG to CMG1, if measured CMG is not CMG1..
- `BUS_WRITE_TOTAL_CMG2` uses event code `0x31A`: This event counts write transactions from measured CMG to CMG2, if measured CMG is not CMG2..

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for Fujitsu A64FX. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
