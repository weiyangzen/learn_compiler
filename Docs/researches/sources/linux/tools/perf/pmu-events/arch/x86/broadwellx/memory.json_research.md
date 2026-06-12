# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/memory.json

## Purpose

This file defines BroadwellX memory-related raw PMU events for perf. It is an array of 58 event records covering TSX/HLE and RTM retired transactions, memory uops retired, load hit/miss locations, L3 hit/miss outcomes, remote/local DRAM and HITM cases, locked/split-lock related behavior, and offcore or MSR-filtered memory response events. These records support memory-bound metrics, cache/memory latency analysis, and direct perf event selection.

## Important APIs/data structures

Each event object follows the pmu-events raw descriptor format:

- `EventName`: named event such as `HLE_RETIRED.ABORTED`, `HLE_RETIRED.COMMIT`, `MEM_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, or `MEM_LOAD_UOPS_L3_MISS_RETIRED.*`.
- `EventCode` and `UMask`: hardware event encoding.
- `Counter`: allowed programmable counters.
- `PEBS` and `Data_LA`: precise-event and data-address sampling markers, present on selected load/memory records.
- `MSRIndex` and `MSRValue`: MSR filter programming used by a large subset of offcore-style memory response events.
- `Errata`: BroadwellX-specific caveat tags on selected records.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: human-facing semantics.

## Control flow

The file is declarative. perf reads a selected event descriptor, programs the core PMU and any required MSR filter, and collects counts or samples. Higher-level analysis flows through `bdx-metrics.json`, where memory events are combined into ratios and latency/bandwidth estimates for memory bound, L1/L2/L3 bound, DRAM bound, data sharing, store bound, and remote/local access categories.

TSX/HLE records form one visible cluster at the beginning of the file, while load-retirement and offcore-memory-response events form the main dependency surface for memory hierarchy metrics.

## Dependencies

The file depends on BroadwellX PMU definitions, PEBS support, data linear address attribution, and x86 MSR filter handling in perf. It also depends on event-name compatibility with metric expressions in `bdx-metrics.json`. Some records are semantically tied to TSX/HLE behavior, so platform microcode or feature availability can affect whether the events are meaningful.

## Integration points

This file integrates with perf's generated BroadwellX event tables and with metrics under memory, memory latency, memory bandwidth, offcore, data sharing, lock contention, and top-down backend-bound groups. It is exposed through `perf list`, `perf stat -e`, and sampling commands that may use PEBS/Data_LA for memory attribution.

## Risks

Memory PMU events are among the more fragile entries because offcore filters require correct `MSRIndex`/`MSRValue` pairs. A valid-looking JSON object can still program the wrong response filter. PEBS/Data_LA capability flags must be accurate, or memory sampling can fail or lack expected address data. Errata-tagged events may overcount, undercount, or require workload-specific interpretation.

TSX/HLE counters are feature-dependent and can be affected by microcode or disabled transactional memory support. Remote/local DRAM and HITM-style events also depend on platform topology, socket configuration, and uncore visibility.

## Test/build signals

The file should parse as JSON with 58 records. Static checks should verify required raw fields, uniqueness of `EventName`, and consistency of memory event references from `bdx-metrics.json`. Build-time pmu-events generation should succeed. Runtime checks should include `perf list`, representative `perf stat -e` runs for retired memory uops and load hit/miss locations, and, where permissions/hardware allow, PEBS memory sampling and offcore-filtered events.
