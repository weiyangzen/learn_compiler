# Research: sources/linux/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-ddrc.json

## Purpose
`uncore-ddrc.json` defines 8 HiSilicon Hip08 perf PMU table entries for HiSilicon DDR controller uncore counters. In this file the entry mix is 8 uncore events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `ConfigCode`, `EventName`, `Unit`. Important names from the start of the table are:

- `flux_wr` uses config code `0x00` on unit `hisi_sccl,ddrc`: DDRC total write operations.
- `flux_rd` uses config code `0x01` on unit `hisi_sccl,ddrc`: DDRC total read operations.
- `flux_wcmd` uses config code `0x02` on unit `hisi_sccl,ddrc`: DDRC write commands.
- `flux_rcmd` uses config code `0x03` on unit `hisi_sccl,ddrc`: DDRC read commands.
- `pre_cmd` uses config code `0x04` on unit `hisi_sccl,ddrc`: DDRC precharge commands.
- `act_cmd` uses config code `0x05` on unit `hisi_sccl,ddrc`: DDRC active commands.

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ConfigCode` bind an event name to an uncore PMU unit so `perf list` and `perf stat` can address the right device type. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on uncore PMU unit names `hisi_sccl,ddrc`. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for HiSilicon Hip08. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. The `Unit` field connects these aliases to uncore devices rather than core PMU counters. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Uncore entries must keep `Unit`, `Compat`, and config values aligned with the corresponding hardware PMU instance. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; generated uncore aliases retain the expected `Unit` and optional `Compat` filters; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
