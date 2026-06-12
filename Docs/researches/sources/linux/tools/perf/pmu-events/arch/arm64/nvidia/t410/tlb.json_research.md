# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/tlb.json

## Purpose
This file defines 38 NVIDIA T410 translation lookaside buffer events. It covers instruction/data L1 and L2 TLB access/refill accounting, walk-cache or translation-stage hits, prefetch-related TLB refills, and local/broadcast TLB invalidation activity.

## Important APIs/data structures
The JSON array combines standard Arm `ArchStdEvent` records with local `EventName`/`EventCode` records. Important names include `L1I_TLB_REFILL`, `L1D_TLB_REFILL`, `L1D_TLB`, `L1I_TLB`, `L2D_TLB_REFILL`, `L2D_TLB`, `L1D_TLB_REFILL_RD_PF`, `L1I_TLB_REFILL_RD`, `L1I_TLB_REFILL_PRFM`, `S1L2_HIT`, `S2L2_HIT`, `DVM_TLBI_RCVD`, and DSB/TLBI commit events.

## Control flow
Perf imports this file during pmu-events generation and exposes the translation events for T410 systems. Runtime lookup resolves user-provided names to standard Arm encodings or T410-specific event codes before programming PMU counters.

## Dependencies
The file depends on Arm64 standard TLB event definitions, T410 implementation-defined event encodings, and the CPU map that routes NVIDIA T410 systems to this directory. Several events also rely on Arm translation-stage terminology, such as stage-1 and stage-2 translation.

## Integration points
The TLB file integrates with `misc.json`, which also contains translation and IPA-related entries, and with workload analysis that compares instruction/data TLB misses against cache and memory events. TLBI entries are integration points for OS, virtualization, and memory-management profiling.

## Risks
Translation-stage and prefetch-specific event names can be misunderstood without platform documentation. Another risk is double-counting or misattributing translation pressure when standard TLB events and T410-specific sub-events are used together.

## Test/build signals
Signals include JSON validation, successful event table generation, and no missing standard event aliases. Runtime smoke tests can use `perf list` for T410 TLB names and workloads with large address working sets to verify that refill counters respond.
