# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/frontend.json

## Purpose

This file defines Sierra Forest frontend PMU events for Linux `perf`. It contains 13 core events covering branch address clears, frontend-retired top-down categories, instruction-cache accesses and misses, and microcode-sequencer decode activity. It helps diagnose instruction fetch, decode, and frontend redirection limits.

## Important APIs/data structures

The top-level structure is an array of event objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. Event families include `BACLEARS.ANY`, `FRONTEND_RETIRED.*`, `ICACHE.*`, and `MS_DECODED.MS_BUSY`.

## Control flow

The file is declarative. Perf's build-time event tooling converts the JSON entries into event metadata. At runtime, symbolic names from this file are resolved to Sierra Forest core PMU event encodings and programmed through the kernel perf_event interface.

## Dependencies

The file depends on Sierra Forest frontend PMU event encodings and perf's standard x86 JSON event schema. It shares core counters with pipeline, cache, memory, and floating-point events. Frontend-retired events depend on the top-down analysis model used for Sierra Forest.

## Integration points

These events integrate with frontend-bound performance analysis, `perf list`, `perf stat`, and profiles that need to separate instruction cache misses, branch resteers, decode bottlenecks, and CISC/microcode activity. They complement `pipeline.json` top-down events by providing focused frontend categories.

## Risks

Frontend categories can overlap conceptually with top-down pipeline events, so derived metrics should avoid double counting. Instruction-cache events and frontend-retired events may have different units or denominators. Users also need to distinguish branch-clearing activity from retired branch misprediction events.

## Test/build signals

Build signals are JSON validity and generated table inclusion. Runtime signals include `perf list` showing `FRONTEND_RETIRED.*`, `ICACHE.ACCESSES`, and `ICACHE.MISSES` on Sierra Forest. A useful smoke test is a frontend-sensitive workload where icache and branch-resteer events produce nonzero counts.
