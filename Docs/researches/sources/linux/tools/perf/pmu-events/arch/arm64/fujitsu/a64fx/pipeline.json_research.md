# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/pipeline.json

## Purpose
`pipeline.json` defines 33 Fujitsu A64FX perf PMU table entries for pipeline stage, issue, execution, and stall counters. In this file the entry mix is 2 architectural aliases, 31 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`. Important names from the start of the table are:

- `STALL_FRONTEND` uses architectural standard event alias.
- `STALL_BACKEND` uses architectural standard event alias.
- `EAGA_VAL` uses event code `0x1A0`: This event counts valid cycles of EAGA pipeline..
- `EAGB_VAL` uses event code `0x1A1`: This event counts valid cycles of EAGB pipeline..
- `EXA_VAL` uses event code `0x1A2`: This event counts valid cycles of EXA pipeline..
- `EXB_VAL` uses event code `0x1A3`: This event counts valid cycles of EXB pipeline..

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ArchStdEvent` forward a standard ARM event name into this model-specific catalog, sometimes adding a local description. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on ARM architectural standard event names from the PMU event namespace; implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for Fujitsu A64FX. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
