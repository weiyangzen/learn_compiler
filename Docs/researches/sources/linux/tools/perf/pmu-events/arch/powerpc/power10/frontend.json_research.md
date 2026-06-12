# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/frontend.json

## Purpose
This file defines 24 Power10 frontend and translation-related PMU events. It includes DTLB/ITLB hit sizes, ERAT misses, instruction completion/dispatch conditions, issue grouping, and no-instruction-available counters.

## Important APIs/data structures
Each entry uses `EventName`, `EventCode`, and `BriefDescription`. Representative names include `PM_DTLB_HIT_2M`, `PM_ITLB_HIT_64K`, `PM_DTLB_HIT`, `PM_1PLUS_PPC_CMPL`, `PM_IERAT_MISS`, `PM_DERAT_MISS`, `PM_INST_DISP`, `PM_INST_FROM_L1`, `PM_CYC_INST_DISP`, `PM_NO_INST_AVAIL`, and related frontend availability or translation events.

## Control flow
Perf imports this JSON file during Power10 pmu-events generation. At runtime, requested frontend aliases are resolved into Power10 event encodings, letting perf count fetch/translation availability and dispatch or completion behavior.

## Dependencies
The file depends on Power10 PMU encodings and frontend terminology such as ERAT, TLB, dispatch, and instruction availability. It also depends on compatibility with generic PowerPC names where aliases overlap.

## Integration points
Frontend events integrate with `cache.json` for instruction-cache analysis, `memory.json` for translation misses, and common metrics that estimate frontend stalls or instruction throughput. They are also useful alongside branch and marked events when diagnosing fetch bottlenecks.

## Risks
Some names mix translation and instruction-availability concepts, so file boundaries may not match user expectations. Overlap with generic aliases can create ambiguity if semantics differ between the compatibility table and the Power10-specific event.

## Test/build signals
Signals include valid JSON, generated table compilation, and `perf list` visibility for frontend aliases. Runtime checks can use instruction-cache pressure, large-page versus small-page workloads, and dispatch-heavy microbenchmarks to observe expected counter changes.
