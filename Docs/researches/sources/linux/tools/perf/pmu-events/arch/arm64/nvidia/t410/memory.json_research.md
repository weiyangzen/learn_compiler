# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/memory.json

## Purpose
`memory.json` defines 11 NVIDIA T410 perf PMU table entries for memory access and memory-related latency counters. In this file the entry mix is 11 architectural aliases, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `PublicDescription`. Important names from the start of the table are:

- `MEM_ACCESS` uses architectural standard event alias: This event counts memory accesses issued by the CPU load/store unit, where those accesses are issued due to load or store operations. This event counts memory accesses regardless of wheth....
- `MEMORY_ERROR` uses architectural standard event alias: This event counts any detected correctable or uncorrectable physical memory errors (ECC or parity) in protected CPU RAMs. On the Core, this event counts errors in the caches (including da....
- `REMOTE_ACCESS` uses architectural standard event alias: This event counts each external bus read access that causes an access to a remote device. That is, a socket that does not contain the PE..
- `MEM_ACCESS_RD` uses architectural standard event alias: This event counts memory accesses issued by the CPU due to Load operations. This event counts any memory Load access, no matter whether the data is received from any level of cache hierar....
- `MEM_ACCESS_WR` uses architectural standard event alias: This event counts memory accesses issued by the CPU due to Store operations. This event counts any memory Store access, no matter whether the data is located in any level of cache or exte....
- `LDST_ALIGN_LAT` uses architectural standard event alias: This event counts the number of memory Read and Write accesses in a cycle that incurred additional latency due to the alignment of the address and the size of data being accessed, which r....

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ArchStdEvent` forward a standard ARM event name into this model-specific catalog, sometimes adding a local description. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on ARM architectural standard event names from the PMU event namespace. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for NVIDIA T410. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
