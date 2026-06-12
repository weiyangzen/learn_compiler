# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/memory.json

## Purpose
Defines Meteor Lake memory-related PMU aliases for perf. The 39 entries describe cache-miss stall cycles, load-head retirement stalls, memory-ordering machine clears, sampled load latency thresholds, store samples, page-split misaligned references, OCR request classifications, and offcore L3-miss demand-data-read activity.

## Important APIs/data structures
The file is a JSON array of raw event alias records. Common fields are `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`; optional fields include `CounterMask` for cycle/stall qualification, `Data_LA` for data linear-address sampling events, and `MSRIndex`/`MSRValue` for latency-threshold or offcore response selectors. There are 24 `cpu_core` entries and 15 `cpu_atom` entries. Representative families include `CYCLE_ACTIVITY.*`, `MEMORY_ACTIVITY.*`, `LD_HEAD.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.DEMAND_*`, and `OFFCORE_REQUESTS*`.

## Control flow
Perf reads this declarative data through the pmu-events generation path. Alias resolution maps a requested event name to the Meteor Lake unit-specific record, then programs the event select, umask, counter mask, and any required MSR selector. The control path differs by family: `LD_HEAD.*` and `MACHINE_CLEARS.*` are direct core/atom events, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` uses MSR `0x3F6` thresholds and data address sampling, and OCR/offcore events use MSR values to classify request source or outstanding miss behavior.

## Dependencies
The encodings depend on Meteor Lake's hybrid PMU event definitions. Core entries rely on memory activity, cycle activity, memory transaction retired, OCR, and offcore request facilities; atom entries rely on LD_HEAD, machine clear, misaligned reference, and selected OCR encodings. Events with `MSRIndex` require perf to preserve the exact selector value, especially the load-latency thresholds from 4 through 2048 cycles and the OCR demand data/read/RFO classifications.

## Integration points
This file integrates with perf's generated x86 event tables and with higher-level memory-bound metrics in the Meteor Lake metric set. It complements frontend, cache, virtual-memory, and pipeline event files by separating memory latency, demand-load miss stalls, page splits, RFO/data/code read responses, load buffer head stalls, and memory-ordering clears. The `Unit` field is again central for hybrid integration because core and atom PMUs expose overlapping names such as `MACHINE_CLEARS.MEMORY_ORDERING`, `OCR.DEMAND_DATA_RD.DRAM`, and `OCR.DEMAND_RFO.L3_MISS`.

## Risks
Several event names are duplicated across units and sometimes across OCR encodings, so tooling must scope aliases by PMU unit rather than only by name. The file mixes cycles, stalls, retired/sample events, request counts, and outstanding-request cycles; direct arithmetic across families can produce invalid conclusions. Load-latency events are randomly selected samples with thresholds encoded in MSR `0x3F6`, so they are not equivalent to exact total load counts. OCR and offcore events can be especially sensitive to MSR selector mistakes.

## Test/build signals
Build signals are JSON validity, generated alias table acceptance, and preservation of optional fields such as `CounterMask`, `Data_LA`, `MSRIndex`, and `MSRValue`. Runtime signals include `perf list` exposing the memory aliases on Meteor Lake and smoke tests that accept representative events such as `cpu_core/MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128/`, `cpu_core/OCR.DEMAND_DATA_RD.L3_MISS/`, `cpu_atom/LD_HEAD.L1_MISS_AT_RET/`, and `cpu_core/OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD/` on matching hardware.
