# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/memory.json

## Purpose

`memory.json` defines Broadwell-DE events for transactional memory, memory ordering clears, misaligned references, and retired load-latency thresholds. It supports direct analysis of HLE/RTM behavior and feeds derived metrics for memory ordering, load latency, split/misaligned access, and transactional abort diagnostics.

## Important APIs and Data Structures

- The file is a JSON array of 39 event objects.
- Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Special fields include `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Errata`.
- Event families are `HLE_RETIRED`, `RTM_RETIRED`, `TX_EXEC`, `TX_MEM`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, and `MACHINE_CLEARS`.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events use PEBS and latency-threshold MSR programming through `MSRIndex`/`MSRValue`.

## Control Flow

Perf consumes this file as metadata. At build time, it becomes a generated event lookup table. At runtime, perf programs the event selector, umask, and any required MSR threshold state before collecting counts or samples. Transactional memory events record starts, commits, aborts, and abort causes; load-latency events bucket retired loads by latency threshold; machine-clear events identify memory ordering pipeline clears.

The conceptual diagnostic flow starts with broad transactional or memory-latency symptoms, then drills into abort categories, load-latency thresholds, misalignment, and memory-ordering clears. PEBS/Data_LA events can add sampled attribution when supported.

## Dependencies

The file depends on Broadwell-DE PMU encodings, Intel TSX/HLE/RTM behavior, perf's PEBS support, perf support for latency threshold MSR programming, and generic counter availability. Derived metrics in `bdwde-metrics.json` reference memory-clear, latency, split-access, and transactional-memory event names.

## Integration Points

Memory events integrate with direct `perf stat` and `perf record` workflows, TMA memory-bound metrics, and transaction-focused profiling. The load-latency events connect hardware counting with data-address sampling, while TSX events help distinguish capacity/conflict aborts, unfriendly instructions, faults, and other abort causes.

## Risks

PEBS and MSR-backed latency events are more fragile than simple count events because they require correct kernel support, threshold programming, and sampling configuration. TSX availability may vary by CPU configuration and microcode policy, so transactional events can be unsupported or uninformative on some systems. Errata annotations on load-latency events mean counts must be interpreted cautiously.

## Test and Build Signals

Build signals are valid JSON and successful PMU table generation. Runtime signals include `perf list` entries for HLE/RTM, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, and `MISALIGN_MEM_REF.*`; direct `perf stat` success on representative events; and PEBS sampling success for load latency where hardware supports it. Known TSX workloads should exercise start, commit, and abort counters, while memory-latency microbenchmarks should show increasing selectivity at higher latency thresholds.
