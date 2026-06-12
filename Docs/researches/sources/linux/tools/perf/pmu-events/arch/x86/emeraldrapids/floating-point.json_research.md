# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/floating-point.json

## Purpose

This file defines raw Emerald Rapids core PMU events for floating-point activity. It supplies perf with event selector metadata for FP divide activity, floating-point assists, FP dispatch by vector port, retired SSE/AVX arithmetic at multiple vector widths, and half-precision retired arithmetic events.

The file contains 28 event descriptors grouped by event-name families: `ARITH`, `ASSISTS`, `FP_ARITH_DISPATCHED`, `FP_ARITH_INST_RETIRED`, and `FP_ARITH_INST_RETIRED2`.

## Important APIs/Data Structures

Each top-level object is a raw perf event descriptor. Important fields are:

- `EventName`: user-facing event name, for example `FP_ARITH_INST_RETIRED.512B_PACKED_SINGLE`.
- `EventCode`: hardware event select value such as `0xb0`, `0xc1`, `0xb3`, `0xc7`, or `0xcf`.
- `UMask`: unit mask that selects the sub-event.
- `Counter`: valid programmable counter set, usually `0,1,2,3,4,5,6,7`.
- `CounterMask`: used by `ARITH.FPDIV_ACTIVE` to count active cycles with a minimum threshold.
- `SampleAfterValue`: default sampling period for perf sampling users.
- `BriefDescription` and optional `PublicDescription`: displayed by perf and used to document caveats.

Key event groups are:

- `ARITH.FPDIV_ACTIVE`: cycles where FP divide activity is active.
- `ASSISTS.FP` and `ASSISTS.SSE_AVX_MIX`: microcode FP assists and vector-mixing assists.
- `FP_ARITH_DISPATCHED.*`: dispatch counts for FP arithmetic ports or vector pipes, with explicit aliases between `PORT_0`/`V0`, `PORT_1`/`V1`, and `PORT_5`/`V2`.
- `FP_ARITH_INST_RETIRED.*`: retired scalar, 128-bit, 256-bit, 512-bit, aggregate vector, and FLOP-width bucket events.
- `FP_ARITH_INST_RETIRED2.*`: half-precision scalar, complex scalar, vector, and packed-width retired arithmetic events.

## Control Flow

There is no executable control flow in the file. Perf consumes it as a lookup table:

1. The Emerald Rapids event map is selected for the running CPU.
2. A user or metric expression names a floating-point event.
3. Perf maps `EventName` to `EventCode`, `UMask`, counter constraints, and sampling defaults.
4. The kernel programs a compatible PMU counter.
5. Counts or samples are reported directly, or the event participates in a derived metric from another JSON file.

Alias entries intentionally map different `EventName` values to the same `EventCode` and `UMask`; the control path treats them as distinct names resolving to the same selector.

## Dependencies

The definitions depend on Emerald Rapids PMU semantics for event codes `0xb0`, `0xb3`, `0xc1`, `0xc7`, and `0xcf`. The retired arithmetic descriptions depend on Intel's instruction classification for SSE, AVX, AVX-512, scalar, packed, single precision, double precision, and half precision operations.

Several public descriptions state that DAZ and FTZ flags in `MXCSR` should be set when using the retired FP arithmetic events. That is a measurement precondition rather than a JSON dependency, but it matters for interpreting counts.

The file also depends on perf's pmu-events schema recognizing standard fields such as `Counter`, `CounterMask`, `EventCode`, `UMask`, and `SampleAfterValue`.

## Integration Points

These events are direct inputs to perf event selection and to higher-level metrics in `emr-metrics.json`, especially FLOP, FP arithmetic utilization, FP scalar/vector, FP divider, and assist-related topdown metrics.

Typical integration paths include:

- `perf list` showing floating-point event names and descriptions.
- `perf stat -e FP_ARITH_INST_RETIRED.*` for instruction mix and FLOP-rate analysis.
- `perf record -e ASSISTS.FP` or sampling with the default `SampleAfterValue`.
- Derived metrics that combine these events with instruction counts, cycle counts, or topdown slot quantities.

## Risks

The biggest risk is semantic over-counting or under-counting if users treat instruction counts as operation counts. Many descriptions explicitly note that packed widths represent multiple operations and that DPP or FMA-style instructions may count twice.

Alias events can confuse aggregation if a user selects both alias names in one run and interprets them as independent counters.

The `FP_ARITH_INST_RETIRED2.SCALAR` entry has a `UMask` of `0x3`, while `SCALAR_HALF` and `COMPLEX_SCALAR_HALF` use component masks. That is likely intentional aggregation, but it makes duplicate counting possible if aggregate and component events are summed together.

Sampling defaults vary from `100003` to `2000003` and `1000003`; changing them could significantly alter sample volume. Counter availability must also be respected by perf scheduling.

## Test/Build Signals

Useful validation signals for this file are:

- JSON parses cleanly and passes the pmu-events schema accepted by the perf build.
- `perf list` exposes all 28 floating-point events with expected aliases.
- Event encoding tests confirm that each `EventName` resolves to the specified `EventCode` and `UMask`.
- Representative `perf stat` runs can count scalar, vector, and half-precision arithmetic events on Emerald Rapids hardware.
- Derived FLOP/topdown metrics resolve all referenced FP events without missing-name errors.
