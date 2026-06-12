# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/other.json

## Purpose

This JSON file defines a small set of Tiger Lake PMU events that do not fit cleanly into cache, memory, frontend, floating-point, or pipeline categories. It covers core turbo-license residency and streaming-write offcore responses.

## Important APIs and Data Structures

The file is an array of 4 event records with `EventName`, `EventCode`, `UMask`, `Counter`, `MSRIndex`, `MSRValue`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, and `CORE_POWER.LVL2_TURBO_LICENSE` count cycles in non-AVX, AVX2, and AVX-512 turbo-license classes. `OCR.STREAMING_WR.ANY_RESPONSE` uses an offcore response filter for streaming stores.

## Control Flow

Perf maps the three core-power records directly to event code `0x28` with different umasks. The OCR streaming-write record uses the paired `0xB7, 0xBB` event code form plus `MSRIndex`/`MSRValue` to filter offcore responses. All records list generic core counters as eligible targets.

## Dependencies

The records depend on Tiger Lake PMU semantics for turbo-license levels and offcore response filtering. The OCR event depends on perf correctly programming the MSR filter. The file also depends on the core counter inventory defined by `counter.json`.

## Integration Points

Turbo-license events connect power/frequency behavior with floating-point and vector workloads. The streaming-write OCR event integrates with cache and offcore-request analysis where non-temporal stores or write-combining behavior are relevant.

## Risks

Turbo-license counts can be mistaken for actual frequency residency; they identify license class cycles that may clip turbo behavior. The AVX-512 license event may be workload- or SKU-dependent. The streaming-write event relies on an MSR filter, so parser or hardware support issues can silently change what is counted.

## Test/Build Signals

Build validation should preserve all four records and the OCR MSR fields. Runtime signals include vector workloads increasing the appropriate turbo-license class and streaming-store microbenchmarks increasing `OCR.STREAMING_WR.ANY_RESPONSE`.
