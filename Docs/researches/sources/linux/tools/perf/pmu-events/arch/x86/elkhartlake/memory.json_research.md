# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/memory.json

## Purpose

This JSON file defines Elkhart Lake memory-system PMU events outside the main cache category. It focuses on memory-ordering machine clears, page-split misaligned references, and many offcore-response request classes for code reads, data reads, RFOs, writebacks, prefetches, streaming writes, uncached accesses, and local DRAM or L3 miss outcomes.

The file contains 60 event records and is heavily centered on `OCR.*` offcore-response definitions.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Many `OCR.*` records include `MSRIndex` and `MSRValue`, which are critical because they select the offcore request and response filters behind a shared event encoding.

The most important event families are `MACHINE_CLEARS.MEMORY_ORDERING`, `MISALIGN_MEM_REF.*_PAGE_SPLIT`, and `OCR.*`. Some `OCR.DEMAND_DATA_RD.*` records are marked deprecated and point users to `OCR.DEMAND_DATA_AND_L1PF_RD.*` replacements.

## Control Flow

Perf's build tooling converts the array into generated model-specific event tables. At runtime, a selected `OCR.*` event causes perf to program the base event code and umask plus the associated offcore response MSR filter. Non-OCR events use ordinary event-code and umask programming.

There is no procedural control flow inside the file. The shared `EventCode` value for many `OCR.*` records means the effective runtime behavior is determined by the data tuple of event code, umask, and MSR value.

## Dependencies

This file depends on Elkhart Lake offcore-response MSR semantics and perf's support for `MSRIndex` and `MSRValue`. It also depends on the x86 PMU backend correctly handling deprecated aliases and on `counter.json` for four generic programmable counters.

It overlaps conceptually with `cache.json`, which also contains offcore and load-retirement events, but this memory file emphasizes request classes and response locality rather than cache hit-level retirement counts.

## Integration Points

The `OCR.*` definitions integrate with perf's offcore response programming path. They are useful for memory locality analysis, bandwidth source attribution, and distinguishing demand code reads, demand data reads, RFOs, hardware prefetches, writebacks, streaming writes, and uncached traffic.

The page-split and memory-ordering events integrate with pipeline investigation because they can explain machine clears or load/store stalls seen in broader topdown analysis.

## Risks

The largest risk is wrong or stale `MSRValue` filters for `OCR.*` events, since many records share the same base encoding. A visually minor MSR-value error can silently turn one request class into another. Deprecated records are another risk: preserving compatibility is useful, but formulas should avoid deprecated `OCR.DEMAND_DATA_RD.*` names when replacements exist.

The distinction between `DRAM`, `LOCAL_DRAM`, `L3_MISS`, and `L3_MISS_LOCAL` must be interpreted in the context of the platform. On client parts with simpler topology, some names may still be inherited from a broader Intel vocabulary.

## Test/Build Signals

Source validation includes successful JSON parsing as a 60-record array and spot-checking that `OCR.*` records include the expected `MSRIndex` and `MSRValue` fields. Build validation is successful pmu-events generation. Runtime smoke tests include `perf stat -e MISALIGN_MEM_REF.LOAD_PAGE_SPLIT,OCR.DEMAND_DATA_AND_L1PF_RD.L3_MISS` on an Elkhart Lake system.
