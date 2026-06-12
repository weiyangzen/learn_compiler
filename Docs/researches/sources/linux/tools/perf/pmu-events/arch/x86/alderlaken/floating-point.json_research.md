# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/floating-point.json

## Purpose
Defines four Alder Lake-N floating-point assist and divider events: ARITH.FPDIV_ACTIVE, ARITH.FPDIV_UOPS, MACHINE_CLEARS.FP_ASSIST, and UOPS_RETIRED.FPDIV.

## Important APIs/data structures
The top-level structure is a JSON array with 4 entries. 4 entries define raw PMU aliases with `EventName`; representative names include `ARITH.FPDIV_ACTIVE`, `ARITH.FPDIV_UOPS`, `MACHINE_CLEARS.FP_ASSIST`, `UOPS_RETIRED.FPDIV`. Observed fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
The file is a compact raw event table. Perf loads each object, exposes the alias, and programs the core PMU using EventCode and UMask when a user or metric requests it.

## Dependencies
Depends on core PMU support for arithmetic divider activity, retired divider uops, and FP-assist machine clears. It is often interpreted alongside pipeline divider events and Topdown bad-speculation or machine-clear metrics.

## Integration points
Provides the FP-specific raw events that can explain floating-point divide pressure or FP assist overhead in perf stat and perf record workflows.

## Risks
Small files are easy to overlook in model updates, and ARITH.FPDIV_UOPS versus UOPS_RETIRED.FPDIV may be confused because one is execution-side and the other is retirement-side.

## Test/build signals
A JSON parse plus perf list visibility is sufficient for build coverage. Runtime validation should run workloads with known FP division and FP-assist behavior and verify the relevant aliases increment.
