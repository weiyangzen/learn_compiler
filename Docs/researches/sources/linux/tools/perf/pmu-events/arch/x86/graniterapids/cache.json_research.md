# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/cache.json

## Purpose

This JSON file defines Granite Rapids core cache and memory-access PMU aliases for perf. It contains 121 core event objects covering L1D behavior, L2 requests and transitions, LLC hit/miss retirement, offcore request classes, outstanding offcore cycles, software prefetch accesses, memory instruction retirement, and a large set of `OCR` offcore-response aliases.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Some entries also use `CounterMask`, `EdgeDetect`, `MSRIndex`, `MSRValue`, `Data_LA`, and retirement-latency fields such as `RetirementLatencyMin`, `RetirementLatencyMean`, and `RetirementLatencyMax`.

The largest event family is `OCR` with 35 offcore-response aliases. Other significant families include `L2_RQSTS`, `MEM_INST_RETIRED`, `MEM_LOAD_RETIRED`, `OFFCORE_REQUESTS_OUTSTANDING`, `OFFCORE_REQUESTS`, `L1D_PEND_MISS`, `MEM_LOAD_L3_MISS_RETIRED`, and `SW_PREFETCH_ACCESS`. The file does not declare a `Unit`, so these aliases are core PMU events rather than uncore PMU events.

## Control Flow

The file has declarative data flow. Perf event tooling reads each event object and exposes it as a named core PMU alias. At runtime, perf programs the event code, mask, optional counter mask or edge detection, and any offcore MSR selector required by the alias. `OCR` and offcore-request events are especially data-driven because the event alias may require an `MSRIndex` and `MSRValue` in addition to the ordinary event selector.

## Dependencies

The table depends on Granite Rapids core PMU support for the listed cache, memory, and offcore event encodings. It also depends on perf support for offcore-response MSR programming and optional latency metadata. Entries with `Data_LA` and retirement-latency fields depend on perf consumers recognizing those fields as metadata for data linear-address or latency-oriented event use.

## Integration Points

These aliases integrate with perf's Granite Rapids event catalog for core cache analysis. They are used by perf stat, perf record, and derived tooling to inspect cache miss rates, L2 and L3 behavior, offcore response types, software prefetch effectiveness, and memory instruction behavior. The file pairs naturally with Granite Rapids floating-point and counter metadata files in the same directory: cache events explain memory-side stalls, floating-point events explain arithmetic demand, and counter metadata constrains available hardware slots.

## Risks

Offcore events are more fragile than simple events because selector programming spans normal event fields and MSR fields. A malformed `MSRValue` or lost `MSRIndex` would produce a valid-looking alias with wrong semantics. Some entries use counter masks or edge detection, so treating all events as simple occurrence counters can misrepresent cycles, thresholds, or transitions. The file mixes low-level access counts with retired-memory events and latency metadata, so consumers should avoid aggregating unrelated families without understanding their measurement domain.

## Test/Build Signals

The file parses as valid JSON. Build validation should ensure that optional fields such as `MSRIndex`, `MSRValue`, `CounterMask`, `EdgeDetect`, `Data_LA`, and retirement-latency metadata are preserved. Runtime smoke tests should confirm that representative aliases from `L1D`, `L2_RQSTS`, `MEM_LOAD_RETIRED`, `OFFCORE_REQUESTS`, and `OCR` appear in perf's Granite Rapids event list and that offcore aliases program successfully on supported hardware.
