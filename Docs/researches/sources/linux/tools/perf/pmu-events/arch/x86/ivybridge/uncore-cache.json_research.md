# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/uncore-cache.json

## Purpose

This file defines Ivy Bridge CBOX uncore cache events. Its 25 descriptors expose cache lookup state filters and cross-snoop response outcomes for LLC/coherency analysis at the package uncore level.

## Important APIs/Data Structures

The file is a JSON array of uncore event descriptors using `EventName`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Counter`, and `BriefDescription`. All entries target `Unit: CBOX`. The main families are `UNC_CBO_CACHE_LOOKUP.*`, which separates MESI-state and request-type lookup filters, and `UNC_CBO_XSNP_RESPONSE.*`, which classifies external, cross-core, and eviction snoop responses as hit, hit modified, or miss.

## Control Flow

Perf consumes this declarative data during event-table generation. When a user selects one of these uncore aliases, perf routes the encoding to the CBOX PMU instance rather than the core PMU. The `PerPkg` field indicates package-level aggregation expectations for these uncore counters.

## Dependencies

The file depends on Ivy Bridge CBOX uncore PMU support in perf and kernel uncore drivers. It also depends on the model-specific meaning of CBOX lookup state masks and cross-snoop response masks. It is related to, but separate from, core cache events because these counters observe LLC/coherency traffic outside a single core pipeline.

## Integration Points

These events integrate with `perf list` uncore output, package-level `perf stat` runs, and cache/coherency studies that need LLC lookup or snoop response visibility. They complement core load-miss and offcore-response events by showing CBOX-level cache state and snoop outcomes.

## Risks

Uncore events may require the correct package/socket scope and may not behave like per-thread core counters. The MESI and request filters are closely related, so choosing `ANY_MESI` instead of a narrower state or request-type event changes the interpretation. Cross-snoop response events can be affected by topology, sharing, and uncore driver availability.

## Test/Build Signals

Signals include JSON validity, generated perf alias availability for CBOX events, successful uncore PMU discovery on Ivy Bridge hardware, and runtime counts that change under LLC-sharing, cache-line bouncing, and memory-access workloads.
