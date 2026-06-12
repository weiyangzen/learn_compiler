# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/memory.json

## Purpose

This file defines Panther Lake memory-specific PMU events focused on load-head stalls, memory-ordering clears, sampled memory transaction latency, misaligned page splits, demand data/RFO offcore responses, and L3-miss outstanding requests. It contains 29 descriptors for `cpu_core` and `cpu_atom`.

## Important APIs and Data Structures

The file is a JSON array of event descriptors. Standard fields include `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, descriptions, and `SampleAfterValue`. Special fields include `Data_LA` for sampled load/store address reporting, `MSRIndex`/`MSRValue` for load-latency thresholds and OCR filters, and `CounterMask` for cycle-qualified outstanding request counts.

Event families are `LD_HEAD`, `MACHINE_CLEARS`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, `OCR`, `OFFCORE_REQUESTS`, and `OFFCORE_REQUESTS_OUTSTANDING`.

## Control Flow

The file contains declarative data only. Perf parses the descriptors, associates them with the correct unit, and programs event selectors plus optional MSR filters when users request these event names. Latency-threshold events are distinguished mostly by `MSRValue`, while several OCR events use the same event name with separate `cpu_core` and `cpu_atom` encodings.

## Dependencies

The descriptors depend on Panther Lake memory-system PMU encodings and PEBS-style sampling support. `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` entries depend on MSR `0x3F6` thresholds. OCR events depend on offcore response registers `0x1a6,0x1a7` and use different event codes or filter values for `cpu_core` and `cpu_atom`.

## Integration Points

These events integrate with perf memory profiling, especially latency sampling and load/store address capture through `Data_LA`. They complement the broader cache event file by focusing on memory transaction samples, L3-miss filters, and atom load-head stall breakdowns. Offcore outstanding events can be used to estimate L3-miss demand-data-read occupancy and cycles with at least one such request pending.

## Risks

Latency events use randomized load sampling and report latency from dispatch to completion, not pure DRAM latency. Their `SampleAfterValue` varies substantially by threshold, so changing defaults can alter sampling behavior. Duplicate OCR event names across core and atom must not be merged. MSR filters are essential to event meaning, and offcore events with comma-separated event codes or MSR indexes require parser support for those encodings.

## Test and Build Signals

Baseline signals are valid JSON parsing and successful perf pmu-events generation. `perf list` should show `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.DEMAND_DATA_RD.*`, and L3-miss offcore events for Panther Lake. Runtime tests should include a PEBS load-latency event with address sampling, one atom `LD_HEAD.*` stall event, and one OCR L3-miss event.
