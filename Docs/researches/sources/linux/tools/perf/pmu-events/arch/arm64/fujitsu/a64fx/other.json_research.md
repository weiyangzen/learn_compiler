# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/other.json

## Purpose
`other.json` defines 31 Fujitsu A64FX perf PMU table entries for A64FX implementation-defined counters not grouped into the main architectural categories. In this file the entry mix is 31 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`. Important names from the start of the table are:

- `UOP_SPLIT` uses event code `0x139`: This event counts the occurrence count of the micro-operation split..
- `LD_COMP_WAIT_L2_MISS` uses event code `0x180`: This event counts every cycle that no operation was committed because the oldest and uncommitted load/store/prefetch operation waits for memory access..
- `LD_COMP_WAIT_L2_MISS_EX` uses event code `0x181`: This event counts every cycle that no instruction was committed because the oldest and uncommitted integer load operation waits for memory access..
- `LD_COMP_WAIT_L1_MISS` uses event code `0x182`: This event counts every cycle that no instruction was committed because the oldest and uncommitted load/store/prefetch operation waits for L2 cache access..
- `LD_COMP_WAIT_L1_MISS_EX` uses event code `0x183`: This event counts every cycle that no instruction was committed because the oldest and uncommitted integer load operation waits for L2 cache access..
- `LD_COMP_WAIT` uses event code `0x184`: This event counts every cycle that no instruction was committed because the oldest and uncommitted load/store/prefetch operation waits for L1D cache, L2 cache and memory access..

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
