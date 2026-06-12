# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/floating-point.json

## Purpose

`floating-point.json` defines the Knights Landing core PMU events that characterize SIMD retirement and floating-point assist behavior. It gives perf named access to FP-assist pipeline clears and retired packed or scalar SIMD micro-ops.

## Important APIs and Data Structures

- The file is a JSON array with three event records.
- The event fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`.
- `MACHINE_CLEARS.FP_ASSIST` uses `EventCode` `0xC3`, `UMask` `0x4`, and counts floating-point operations that required microcode assists.
- `UOPS_RETIRED.PACKED_SIMD` uses `EventCode` `0xC2`, `UMask` `0x40`, and counts retired packed SSE, AVX, AVX2, and AVX-512 micro-ops, including integer SIMD but excluding load-like moves and packed byte/word multiplies.
- `UOPS_RETIRED.SCALAR_SIMD` uses `EventCode` `0xC2`, `UMask` `0x20`, and counts scalar SSE, AVX, AVX2, and AVX-512 micro-ops excluding loads, division, and square root.
- All three events are constrained to counters `0,1` and use `SampleAfterValue` `200003`.

## Control Flow

This is a declarative event catalog. Perf parses the records into generated event tables, then maps user requests for these names to the listed event select and umask values. The two `UOPS_RETIRED` events share the same event code but use different umasks to separate packed and scalar SIMD categories.

## Dependencies

The file depends on Knights Landing PMU support for `MACHINE_CLEARS` and `UOPS_RETIRED` encodings and on the core counter capacity declared in `counter.json`. Its descriptions depend on the PMU's micro-op-level semantics: packed width and mask register activity do not scale the packed SIMD count, and these counters should not be interpreted as instruction counts or FLOP counts without additional model-specific knowledge.

## Integration Points

The events integrate with perf's normal named-event paths such as `perf list`, `perf stat`, and `perf record`. They are useful beside `pipeline.json` because `MACHINE_CLEARS.FP_ASSIST` is a machine-clear source and the SIMD retired-uop events complement the broader `UOPS_RETIRED.*` pipeline counters.

## Risks

The main semantic risk is overinterpreting `UOPS_RETIRED.PACKED_SIMD` as vector instructions or floating-point operations. The public description states it counts micro-ops, ignores vector length for the increment amount, and ignores mask-lane activity. `MACHINE_CLEARS.FP_ASSIST` is also a stall/assist signal, not a direct latency measurement. Counter pressure is likely because Knights Landing exposes only two generic core counters in `counter.json`.

## Test and Build Signals

`jq empty` validates the file as JSON. Build signals include generated perf event tables and `perf list` entries for the three event names. Runtime checks should verify that the two SIMD events can be counted separately on counters `0,1`, and that a workload known to trigger floating-point assists increments `MACHINE_CLEARS.FP_ASSIST`.
