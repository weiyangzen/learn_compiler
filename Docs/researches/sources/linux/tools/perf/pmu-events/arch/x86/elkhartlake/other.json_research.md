# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/other.json

## Purpose

This JSON file collects Elkhart Lake PMU events that do not fit cleanly into cache, memory, frontend, floating-point, pipeline, or virtual-memory categories. It includes bus-lock events, C0 memory-stall variants, hardware interrupt states, and additional offcore-response events for outstanding or any-response request classes.

The file contains 22 event records.

## Important APIs/Data Structures

The file is a JSON array of event objects. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, `EdgeDetect`, `MSRIndex`, `MSRValue`, and `Deprecated`.

Event families include `BUS_LOCK.*`, `C0_STALLS.*`, `HW_INTERRUPTS.*`, and `OCR.*`. Some bus-lock records use edge or cycle-oriented variants, and several OCR records require MSR filter programming.

## Control Flow

Perf's event generation path reads these objects along with other Elkhart Lake category files. At runtime, ordinary events program the core PMU with event code and umask, edge-detect events apply the edge-detection attribute, and `OCR.*` events also program an offcore response MSR according to `MSRIndex` and `MSRValue`.

There is no procedural branching inside the JSON file. The effective behavior is controlled by optional fields on each record.

## Dependencies

This file depends on perf supporting optional event attributes such as `EdgeDetect` and offcore MSR fields. It depends on Elkhart Lake hardware definitions for bus-lock detection, interrupt masking and delivery, C0 stall classification, and offcore response filters.

It also depends on `counter.json` for generic counter availability and is semantically adjacent to `memory.json` because both define `OCR.*` records.

## Integration Points

The bus-lock events integrate with system performance and contention investigations, especially for workloads using locked memory operations. Hardware interrupt events integrate with latency diagnosis where masked or pending interrupts affect progress. The `OCR.*.OUTSTANDING` records integrate with offcore queue-depth or outstanding-request analysis.

The `C0_STALLS.LOAD_*` events integrate with cache and memory stall analysis by exposing active-core stall cycles attributed to load hits at L2, LLC, or DRAM levels.

## Risks

The miscellaneous nature of this file raises discoverability risk: related events are spread across multiple categories, so users may miss `C0_STALLS.*` here while looking at memory or cache files. Optional fields also raise encoding risk, especially `EdgeDetect` and offcore `MSRValue`.

Some event names are close to events in other files, such as `MEM_BOUND_STALLS.LOAD_*` in `cache.json`; users must avoid assuming the two families count identical conditions.

## Test/Build Signals

The file should parse as a 22-record JSON array. Build validation is successful pmu-events table generation with support for edge-detect and offcore fields. Runtime smoke tests include `perf stat -e BUS_LOCK.ALL,HW_INTERRUPTS.RECEIVED` and, where meaningful, an offcore event such as `OCR.UC_RD.OUTSTANDING`.
