# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/marked.json

## Purpose
This file defines 54 Power10 marked-instruction PMU events. Marked events attribute behavior for selected or marked instructions, including issue, store completion, transfer-source PMC flows, DTLB misses by page size, data/instruction sourcing, and latency-oriented marked memory behavior.

## Important APIs/data structures
Each event object uses `EventName`, `EventCode`, and `BriefDescription`. Representative names include `PM_MRK_INST_ISSUED`, `PM_MRK_ST_DONE_L2`, `PM_MRK_XFER_FROM_SRC_PMC1`, `PM_MRK_XFER_FROM_SRC_CYC_PMC1`, `PM_MRK_DTLB_MISS_1G`, and multiple `PM_MRK_*` source and miss variants that mirror unmarked memory-source categories.

## Control flow
Perf generation imports this Power10 file into model-specific event tables. At runtime, marked aliases program counters that observe behavior for marked instruction streams, which can be used with sampling or targeted attribution workflows.

## Dependencies
The file depends on Power10 marked-event PMU support and event encodings. It also depends on naming consistency with `datasource.json`, where many unmarked and marked memory-source families are defined.

## Integration points
Marked events integrate with Power10 sampled profiling, memory latency/source attribution, and store/load diagnosis. They are especially connected to `datasource.json` and `memory.json`, because marked variants often provide a narrower view of the same hierarchy behavior.

## Risks
Marked-event semantics are more specialized than aggregate counters; users must understand what instructions are marked and how sampling interacts with counting. Name or code misalignment between marked and unmarked variants can break comparative analysis.

## Test/build signals
Signals include JSON validation, no duplicate names, and successful generated Power10 table compilation. Runtime signals include `perf list` visibility and marked-event counters responding during profiling modes or workloads that trigger marked memory operations.
