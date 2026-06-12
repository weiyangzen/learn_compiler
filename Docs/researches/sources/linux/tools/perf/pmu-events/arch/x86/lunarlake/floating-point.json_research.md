# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/floating-point.json

## Purpose

This JSON file defines Intel Lunar Lake floating-point PMU events for perf. It supplies named events for FP divider activity, FP assists, vector-port dispatch, retired FP arithmetic operations, retired FP instruction classes, vector-integer uop execution, and related machine-clear or uop-retired signals.

The file contains 51 event descriptors split across the hybrid units `cpu_core` and `cpu_atom`: 29 descriptors for `cpu_core` and 22 for `cpu_atom`.

## Important APIs/Data Structures

The file is a JSON array of perf event descriptors. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`, `CounterMask`, and `Deprecated`.

Major event families include:

- `ARITH.FPDIV_ACTIVE`, `ARITH.FPDIV_OCCUPANCY`, and `ARITH.FPDIV_UOPS`: FP divide activity, occupancy, and executed divider uops. `ARITH.FPDIV_ACTIVE` exists for both `cpu_core` and `cpu_atom` with different encodings.
- `ASSISTS.FP` and `ASSISTS.SSE_AVX_MIX`: microcode assists related to floating-point and SSE/AVX mixing.
- `FP_ARITH_DISPATCHED.*`: FP arithmetic uops dispatched on vector ports.
- `FP_ARITH_OPS_RETIRED.*`: preferred retired floating-point operation events for scalar and packed 128-bit or 256-bit arithmetic buckets.
- `FP_ARITH_INST_RETIRED.*`: deprecated names or compatibility aliases for older retired FP arithmetic naming.
- `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, and `FP_VINT_UOPS_EXECUTED.*`: atom-side FP and vector-integer accounting.
- `MACHINE_CLEARS.FP_ASSIST` and `UOPS_RETIRED.X87`: related recovery and x87-retirement signals.

There are 9 descriptors marked `Deprecated: 1`, all in the `FP_ARITH_INST_RETIRED.*` family, pointing users to the newer `FP_ARITH_OPS_RETIRED.*` names.

## Control Flow

There is no executable control flow in the JSON. Perf's pmu-events tooling parses the descriptors into generated lookup tables. At runtime, event selection maps a name and PMU unit to an event code, mask, counter constraint, counter mask if present, and sampling period.

Hybrid unit selection controls the effective path. For example, `ARITH.FPDIV_ACTIVE` on `cpu_atom` maps to event code `0xcd` with mask `0x2`, while `ARITH.FPDIV_ACTIVE` on `cpu_core` maps to event code `0xb0` with mask `0x1`. Deprecated compatibility names remain selectable but are documented as pointing to newer operation-based names.

## Dependencies

The file depends on perf's pmu-events schema, Lunar Lake hybrid PMU support, and hardware definitions for P-core and E-core floating-point events. It also depends on perf preserving `Deprecated` metadata so user-facing event lists and documentation can steer users toward preferred event names.

Several operation-retirement descriptions depend on Intel's FP instruction classification for scalar, packed single precision, packed double precision, SSE, AVX, DPP, FMA-style instructions, and vector width. Some public descriptions state that DAZ and FTZ flags in `MXCSR` should be set when using the retired FP arithmetic operation events.

## Integration Points

The descriptors integrate with `perf list`, `perf stat`, `perf record`, generated pmu-events tables, and Lunar Lake floating-point or topdown metric expressions. The `Unit` field is the critical integration point because core and atom events can share names while using different event selectors and sometimes different semantics.

The newer `FP_ARITH_OPS_RETIRED.*` names integrate with FLOP-rate and instruction-mix metrics. Deprecated `FP_ARITH_INST_RETIRED.*` entries preserve compatibility for older commands and scripts while indicating the migration path.

## Risks

The biggest interpretation risk is confusing instruction counts, operation counts, and FLOP-equivalent buckets. Packed widths represent multiple element operations, and DPP or FMA-style instructions may count more than once as described in the public descriptions.

Hybrid duplication can also cause wrong results if a metric or user command selects the `cpu_core` encoding for atom cores or vice versa. Deprecated aliases can lead to double counting if users select both old and new names in the same measurement and treat them as independent signals.

The `CounterMask: 1` field on `ARITH.FPDIV_ACTIVE` changes the event into active-cycle style counting. Removing or misapplying that field would alter the meaning from cycles-with-activity to a raw occurrence or occupancy-like count.

## Test/Build Signals

Useful validation signals include clean JSON parsing, successful perf pmu-events generation, and `perf list` displaying all 51 floating-point events with correct `cpu_core` and `cpu_atom` units. Tests should confirm that the 9 deprecated descriptors remain marked deprecated and that duplicate names such as `ARITH.FPDIV_ACTIVE` resolve per PMU unit.

Representative runtime checks should include `perf stat` on divider activity, assists, dispatch-port events, retired scalar/packed FP operation events, and atom-side `FP_FLOPS_RETIRED` or `FP_INST_RETIRED` events on matching Lunar Lake hardware.
