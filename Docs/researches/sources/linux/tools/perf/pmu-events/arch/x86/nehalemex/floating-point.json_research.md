# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/floating-point.json

## Purpose

`floating-point.json` defines 28 Nehalem EX floating-point, MMX, SSE, and SIMD integer events for perf. It covers floating-point assists, executed x87/MMX/SSE uops, FP/MMX transitions, and 64-bit and 128-bit SIMD integer operation categories.

The file supports analysis of vector and floating-point execution mix, assist overhead, and legacy MMX transition costs on Nehalem EX.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. The `FP_ASSIST.*` entries also include `PEBS`.

Important families include `FP_ASSIST`, `FP_COMP_OPS_EXE`, `FP_MMX_TRANS`, `SIMD_INT_128`, and `SIMD_INT_64`.

All entries list programmable counters `0,1,2,3`. Most `FP_COMP_OPS_EXE.*` events share event code `0x10` and differ by unit mask. SIMD integer 128-bit events use event code `0x12`, while 64-bit SIMD integer events use event code `0xFD`.

## Control Flow

The JSON contains no executable control flow. Perf generation maps each dictionary into an alias. Runtime collection programs the selected event code and unit mask on a generic counter.

The PEBS-marked `FP_ASSIST.*` entries can participate in precise sampling for x87 floating-point assists.

## Dependencies

The file depends on Nehalem EX core PMU encodings for floating-point, SSE/MMX, and SIMD integer classes. It also depends on perf's PEBS metadata handling for the three assist events.

It complements `pipeline.json`, which contains some retired SSE/MMX uop events and broader execution/retirement counters used as denominators for floating-point intensity.

## Integration Points

The aliases integrate with `perf stat` for instruction mix and with sampling for assist-heavy code paths. `FP_COMP_OPS_EXE.*` separates x87, MMX, SSE FP, SSE2 integer, packed/scalar, and single/double precision categories.

The SIMD families provide per-operation-class visibility for packed arithmetic, logical, multiply, shift, pack, unpack, and shuffle/move operations.

## Risks

Many events share an event code and differ only by unit mask, so mask accuracy is central. Incorrect masks can misclassify the SIMD or FP execution mix.

The `FP_ASSIST.*` entries are PEBS-capable, but most other entries are counting events. Treating all floating-point aliases as precise would overstate sampling capability.

MMX and SSE terminology reflects Nehalem-era hardware behavior; consumers should avoid mapping these names directly onto newer vector ISA assumptions.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/floating-point.json` reports 28 entries.
- Expected families include `FP_ASSIST`, `FP_COMP_OPS_EXE`, `FP_MMX_TRANS`, `SIMD_INT_128`, and `SIMD_INT_64`.
- `FP_ASSIST.ALL`, `FP_ASSIST.INPUT`, and `FP_ASSIST.OUTPUT` carry `PEBS`.
- Every entry is constrained to counters `0,1,2,3`.
- Perf generation should expose representative aliases such as `FP_COMP_OPS_EXE.SSE_FP`, `SIMD_INT_128.PACKED_ARITH`, and `SIMD_INT_64.SHUFFLE_MOVE`.
