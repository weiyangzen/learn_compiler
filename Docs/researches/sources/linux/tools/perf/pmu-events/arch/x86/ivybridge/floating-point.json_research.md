# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/floating-point.json

## Purpose
This JSON file defines 17 Ivy Bridge core PMU events for floating-point assists, SSE/x87 floating-point operation counts, move elimination, AVX/SSE transition assists, and 256-bit SIMD floating-point activity.

## Important APIs/data structures
The file is a JSON array of event objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Event families include `FP_ASSIST`, `FP_COMP_OPS_EXE`, `MOVE_ELIMINATION`, `OTHER_ASSISTS`, and `SIMD_FP_256`.

## Control flow
The file is declarative. Perf parses each object into generated event metadata and later maps event names such as `FP_ASSIST.ANY`, `FP_COMP_OPS_EXE.SSE_PACKED_DOUBLE`, and `SIMD_FP_256.PACKED_SINGLE` to core PMU encodings. `CounterMask` on selected entries changes the counting condition from raw occurrences to qualified cycles.

## Dependencies
The entries depend on Ivy Bridge core PMU encodings for floating-point and assist events. They also depend on perf's generic event parser for fields such as `CounterMask` and `SampleAfterValue`. Some events count microarchitectural assists rather than architectural instructions, so interpretation depends on Ivy Bridge execution semantics.

## Integration points
These events integrate with perf's Ivy Bridge event list and with metrics that diagnose floating-point throughput, denormal or x87 assists, SIMD utilization, and AVX/SSE transition penalties. They complement frontend, cache, and memory events by covering execution-domain behavior.

## Risks
Floating-point event names can be mistaken for instruction counts even when they count assists, uops, or active cycles. Assist events can have high performance impact but low raw counts, so analyses should normalize by cycles or slots where appropriate. Move elimination events distinguish eliminated and not-eliminated cases; merging them loses the optimization signal.

## Test/build signals
Signals include valid JSON, successful event-table generation, and `perf list` exposing the Ivy Bridge floating-point events. Runtime smoke tests can schedule `FP_ASSIST.ANY`, `FP_COMP_OPS_EXE.SSE_SCALAR_DOUBLE`, `OTHER_ASSISTS.AVX_TO_SSE`, and `SIMD_FP_256.PACKED_DOUBLE` on supported Ivy Bridge hardware.
