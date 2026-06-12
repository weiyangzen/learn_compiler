# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/other.json

## Purpose

This file defines a small set of Ivytown miscellaneous core PMU events. The four descriptors cover privilege-level cycle accounting and split-lock or uncacheable-lock duration.

## Important APIs/Data Structures

The file is a JSON array of event descriptors using `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, and sometimes `PublicDescription`, `SampleAfterValue`, `CounterMask`, and `EdgeDetect`. The event families are `CPL_CYCLES.*` for ring-level cycle tracking and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` for split-lock or UC-lock duration.

## Control Flow

Perf turns the descriptors into aliases during pmu-events generation. Runtime selection programs the core PMU. `CPL_CYCLES.RING0_TRANS` uses edge detection to count transitions rather than simple cycles, while the other cycle events count time spent in matching privilege or lock conditions.

## Dependencies

The data depends on Ivytown PMU encodings for current privilege level and lock-cycle tracking. It also depends on perf support for edge-detected and counter-mask event attributes. OS and lock-contention metrics may reference these aliases for higher-level analysis.

## Integration Points

These aliases integrate with OS-kernel time attribution, user-versus-kernel cycle analysis, transition counting, and lock-path diagnostics. They complement pipeline and memory events when determining whether performance loss is due to kernel execution, ring transitions, or lock handling.

## Risks

Privilege-level cycles can be affected by measurement scope and interrupt/system activity. Transition counts are not equivalent to time spent in ring 0. Split-lock and UC-lock duration is workload- and platform-sensitive, and the event should not be interpreted as general lock contention without corroborating evidence.

## Test/Build Signals

Signals include JSON validity, generated aliases visible in `perf list`, and runtime checks where syscall-heavy workloads move `CPL_CYCLES.RING0_TRANS`, kernel-heavy workloads move ring-0 cycle counters, and split-lock or uncacheable-lock tests affect `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.
