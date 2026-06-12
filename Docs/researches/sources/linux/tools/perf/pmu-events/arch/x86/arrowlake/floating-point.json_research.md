# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/floating-point.json

## Purpose

`floating-point.json` defines Arrow Lake floating-point, vector arithmetic, divider, and FP-assist PMU events for Linux `perf`. It lets users and metric expressions count floating-point instruction retirement, floating-point operation classes, vector port dispatch, divider activity, SSE/AVX transition assists, and related machine clears.

The file is a JSON array of 64 event descriptors consumed by the perf pmu-events generation pipeline.

## Important APIs and Data Structures

Each descriptor follows the perf event-table schema:

- `EventName`: public event name, including families such as `ARITH.FPDIV_ACTIVE`, `FP_ARITH_DISPATCHED.V0`, `FP_ARITH_OPS_RETIRED.128B_PACKED_DOUBLE`, `FP_INST_RETIRED.X87`, and `FP_VINT_UOPS_EXECUTED.ANY`.
- `EventCode` and `UMask`: raw PMU selector values.
- `Counter`: allowed counters, with `cpu_core` using up to counters `0-9` and atom/low-power units using `0-7`.
- `Unit`: target PMU unit. The table includes `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- `CounterMask`: present on 3 cycle-style events, including divider-active events.
- `Deprecated`: present on 11 compatibility aliases.
- `BriefDescription`, optional `PublicDescription`, and `SampleAfterValue`: user-facing metadata and default sampling hints.

The file has 52 unique event names. Deprecated aliases mostly preserve older `FP_ARITH_INST_RETIRED.*` names in favor of `FP_ARITH_OPS_RETIRED.*`, plus `FP_FLOPS_RETIRED.DP` and `FP_FLOPS_RETIRED.SP` aliases.

## Control Flow

This file has no executable control flow. Perf's generated data path handles it:

1. The pmu-events tooling parses the JSON array.
2. Perf records unit-scoped event descriptors keyed by event name and PMU unit.
3. When a user requests an FP event or a metric references one, perf selects the descriptor matching the active PMU.
4. Perf programs `EventCode`, `UMask`, `CounterMask`, and counter constraints.
5. Deprecated aliases remain resolvable but should steer users or metrics toward the newer event names.

The semantic flow inside the table separates lower-level activity events from retired operation events: divider occupancy/activity events indicate pipeline usage, dispatch events attribute FP arithmetic to vector ports, and retired-operation events classify scalar, packed, precision, and width.

## Dependencies

The table depends on perf's x86 PMU event parser and on Arrow Lake hardware definitions for `cpu_core`, `cpu_atom`, and `cpu_lowpower`. It also depends on perf retaining support for deprecated aliases so existing scripts continue to work.

Metric definitions for HPC, `Flops`, `FpScalar`, `FpVector`, and top-down divider or FP arithmetic groups can reference these names. Several descriptions mention architectural prerequisites such as DAZ and FTZ flags for meaningful FP arithmetic counts; the JSON does not enforce those prerequisites.

## Integration Points

The primary integration points are `perf list`, `perf stat`, and derived metric expressions that use FP event names. The `Unit` field is the key integration boundary on hybrid Arrow Lake machines because the same logical event, for example `ARITH.FPDIV_ACTIVE`, has different selectors on `cpu_core` and atom/low-power units.

Deprecated aliases integrate with backward compatibility. They allow older event names to remain visible while pointing users toward `FP_ARITH_OPS_RETIRED.*` where the table has newer operation-count names.

## Risks

The largest risk is semantic confusion between instructions, operations, uops, cycles, and FLOPs. Several event families use similar names but count different things. Metrics must choose the right family and scaling model.

Deprecated aliases can hide drift. If aliases and replacement events stop matching the intended hardware behavior, existing workloads may keep running while reporting inconsistent FP counts.

Some descriptions note that certain packed/FMA/DPP operations count more than once or represent multiple operations per instruction. Consumers that assume one count equals one instruction will misinterpret throughput.

Hybrid unit differences matter. Copying a `cpu_core` selector to atom/low-power or collapsing duplicate names across units would produce wrong programming.

## Test and Build Signals

Useful validation signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/floating-point.json` reports 64 entries.
- The table has 52 unique `EventName` values and uses all three Arrow Lake units: `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- 11 entries are marked `Deprecated`, which should remain parseable.
- 3 entries use `CounterMask`.
- Perf tools generation should accept the table and preserve both replacement names and deprecated aliases.
- Runtime smoke checks on supported hardware would include resolving `ARITH.FPDIV_ACTIVE`, `ASSISTS.FP`, and representative `FP_ARITH_OPS_RETIRED.*` events for the correct PMU unit.
