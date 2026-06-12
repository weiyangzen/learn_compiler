# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/other.json

## Purpose

`other.json` defines a small set of Haswell client PMU events that do not fit cleanly into the larger cache, memory, frontend, pipeline, or virtual-memory categories. The events cover privilege-ring cycle accounting and split-lock or uncacheable lock duration.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Primary fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, and optional modifiers such as `CounterMask` and `EdgeDetect`. The defined events are `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.

## Control Flow

Perf reads these descriptors during PMU event table generation. At runtime, each event name resolves to event code `0x5C` for current privilege level cycle events or `0x63` for lock-cycle duration, with the listed unit mask and any edge or counter-mask constraints applied.

## Dependencies

The file depends on Haswell core PMU event encodings and perf support for basic event selector modifiers. The privilege-level cycle events depend on the CPU's CPL cycle accounting behavior, while the lock-cycle event depends on the hardware's ability to report L1D and L2 lock duration from split locks or uncacheable locks.

## Integration Points

These events integrate with perf's Haswell event namespace as utility counters. Ring cycle events can support OS versus user workload attribution, and the lock-cycle event can feed lock-contention investigation or derived metrics that classify synchronization and memory ordering costs.

## Risks

Because this file is small, missing or incorrect entries are easy to overlook. `CPL_CYCLES.RING0_TRANS` uses both `CounterMask` and `EdgeDetect`, so modifier loss would change it from interval counting to ordinary cycle counting. Lock-cycle interpretation may be workload-sensitive and should not be confused with all lock contention.

## Test/Build Signals

Signals include successful JSON parsing, generated event tables containing all four event names, and `perf stat` accepting each event on Haswell. Functional checks should verify that ring events differ between kernel-heavy and user-heavy workloads and that `RING0_TRANS` applies edge detection.
