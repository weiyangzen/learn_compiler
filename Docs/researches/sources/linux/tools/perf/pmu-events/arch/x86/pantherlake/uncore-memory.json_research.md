# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/uncore-memory.json

## Purpose

`uncore-memory.json` defines Panther Lake uncore integrated memory-controller PMU events for Linux `perf`. It provides named events for counting DRAM command and transfer activity outside the core PMU.

The file is intentionally small: it exposes read CAS commands, write CAS commands, and total data transfers in 32-byte chunks per DDR channel through the `iMC` unit.

## Important APIs/Data Structures

The file is a JSON array with three event descriptor objects:

- `UNC_M_CAS_COUNT_RD`: read CAS commands sent to DRAM.
- `UNC_M_CAS_COUNT_WR`: write CAS commands sent to DRAM.
- `UNC_M_TOTAL_DATA`: total read and write byte transfers to and from DRAM in 32-byte chunks.

Each descriptor uses `BriefDescription`, `EventName`, `EventCode`, `Counter`, `PerPkg`, and `Unit`. All records target `Unit: iMC`, allow counters `0,1,2,3,4`, and set `PerPkg: 1`, indicating package-level uncore accounting rather than per-logical-CPU core accounting.

## Control Flow

The JSON itself has no executable control flow. At build time, perf's PMU event tooling loads this Panther Lake uncore event list into generated metadata. At runtime, a user or metric selects one of the `UNC_M_*` names, perf resolves it to an integrated-memory-controller PMU event code, and the uncore PMU driver programs an `iMC` counter.

Because these are uncore events, collection is organized around package and memory-controller instances, not instruction retirement on a specific CPU thread.

## Dependencies

This file depends on the perf PMU JSON schema, Panther Lake uncore memory-controller event encodings, and kernel support for exposing the integrated memory-controller PMU as `iMC`. It also depends on perf honoring `PerPkg` semantics and counter constraints for uncore units.

The transfer event's interpretation depends on the hardware convention that `UNC_M_TOTAL_DATA` increments once per 32-byte data chunk. Consumers must scale it correctly when deriving bytes or bandwidth.

## Integration Points

The events integrate with `perf list` and `perf stat` for memory bandwidth and DRAM command analysis. Metrics can combine `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, and `UNC_M_TOTAL_DATA` to estimate read/write traffic, command mix, and per-package memory-controller utilization.

These events complement Panther Lake core memory, cache, and pipeline events by measuring actual uncore DRAM traffic rather than core-side misses or requests.

## Risks

The main risks are unit and scaling mistakes. Treating `iMC` events as per-core events, ignoring `PerPkg`, or forgetting that `UNC_M_TOTAL_DATA` counts 32-byte chunks can produce incorrect bandwidth numbers.

Counter availability is also limited to the listed uncore counters. Large event groups may not schedule cleanly if they exceed `iMC` counter capacity or if multiple controller instances are present and not selected as intended.

## Test/Build Signals

Useful signals include JSON syntax validation, successful perf PMU event table generation, and `perf list` showing all three `UNC_M_*` events under the Panther Lake memory-controller PMU. Runtime smoke tests on compatible hardware should verify that read-heavy and write-heavy workloads move the corresponding CAS counters and that `UNC_M_TOTAL_DATA` scales plausibly when converted from 32-byte chunks to bytes.
