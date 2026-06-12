# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/cache.json

## Purpose
Defines 64 Alder Lake-N cache and cache-related stall events, including L2 request hits/misses, LLC references/misses, memory-bound stalls by source level, load-block conditions, OCR demand-read outcomes, SW prefetch access/miss events, and split-lock activity.

## Important APIs/data structures
The top-level structure is a JSON array with 64 entries. 64 entries define raw PMU aliases with `EventName`; representative names include `L2_REQUEST.ALL`, `L2_REQUEST.HIT`, `L2_REQUEST.MISS`, `LONGEST_LAT_CACHE.MISS`, `LONGEST_LAT_CACHE.REFERENCE`, `MEM_BOUND_STALLS.IFETCH`, `MEM_BOUND_STALLS.IFETCH_DRAM_HIT`, `MEM_BOUND_STALLS.IFETCH_L2_HIT`. Observed fields are `BriefDescription`, `Counter`, `Data_LA`, `EventCode`, `EventName`, `MSRIndex`, `MSRValue`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
Perf ingests the JSON objects as raw event aliases. At runtime, selecting an alias resolves its EventCode and optional UMask, then programs the relevant core PMU counter.

## Dependencies
Entries depend on Alder Lake-N architectural PMU encodings and on consistent naming shared with adln-metrics formulas. Many events share EventCode 0x34 or OCR-style names with different UMask values that separate L2, LLC, DRAM, MMIO, and snoop responses.

## Integration points
Used directly by perf users and indirectly by metrics that need cache hierarchy, memory-bound stall, or prefetch behavior. It complements memory.json and virtual-memory.json by focusing on cache residency and response source rather than address translation.

## Risks
Mask-level distinctions are easy to misuse when aggregating stall sources; several events count cycles rather than occurrences. Deprecated or narrowly defined events should not be promoted into stable metrics without checking descriptions.

## Test/build signals
JSON validity and generated alias availability are the main build signals. Runtime checks should compare perf list visibility for L2_REQUEST.*, LONGEST_LAT_CACHE.*, MEM_BOUND_STALLS.*, and OCR.* aliases.
