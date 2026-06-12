# Research: sources/linux/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/uncore-hha.json

## Purpose
`uncore-hha.json` defines 26 HiSilicon Hip08 perf PMU table entries for HiSilicon HHA/home-agent uncore counters. In this file the entry mix is 26 uncore events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `ConfigCode`, `EventName`, `Unit`. Important names from the start of the table are:

- `rx_ops_num` uses config code `0x00` on unit `hisi_sccl,hha`: The number of all operations received by the HHA.
- `rx_outer` uses config code `0x01` on unit `hisi_sccl,hha`: The number of all operations received by the HHA from another socket.
- `rx_sccl` uses config code `0x02` on unit `hisi_sccl,hha`: The number of all operations received by the HHA from another SCCL in this socket.
- `rx_ccix` uses config code `0x03` on unit `hisi_sccl,hha`: Count of the number of operations that HHA has received from CCIX.
- `rx_wbi` uses config code `0x4` on unit `hisi_sccl,hha`: Count of the number of WriteBackI operations that HHA has received.
- `rx_wbip` uses config code `0x5` on unit `hisi_sccl,hha`: Count of the number of WriteBackIPtl operations that HHA has received.

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ConfigCode` bind an event name to an uncore PMU unit so `perf list` and `perf stat` can address the right device type. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on uncore PMU unit names `hisi_sccl,hha`. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for HiSilicon Hip08. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. The `Unit` field connects these aliases to uncore devices rather than core PMU counters. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Uncore entries must keep `Unit`, `Compat`, and config values aligned with the corresponding hardware PMU instance. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; generated uncore aliases retain the expected `Unit` and optional `Compat` filters; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
