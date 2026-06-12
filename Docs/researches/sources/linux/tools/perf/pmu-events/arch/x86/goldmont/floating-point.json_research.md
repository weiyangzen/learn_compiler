# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/floating-point.json

## Purpose

`floating-point.json` defines three Goldmont core PMU aliases related to floating-point division and floating-point assist behavior. The file is a small declarative event table for diagnosing expensive floating-point operations or assists.

## Important APIs/data structures

The top-level JSON value is an array of three event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, `PEBS`, and `SampleAfterValue`.

The aliases are:

- `CYCLES_DIV_BUSY.FPDIV` for cycles when the floating-point divider is busy.
- `MACHINE_CLEARS.FP_ASSIST` for machine clears caused by floating-point assists.
- `UOPS_RETIRED.FPDIV` for retired floating-point divide uops.

`PEBS` appears on selected entries, indicating support for precise sampling where the hardware and perf path allow it. `SampleAfterValue` provides default sampling periods.

## Control flow

There is no in-file control flow. Perf reads these objects, generates aliases, and maps selected event names to raw core PMU programming values. The events are independent aliases rather than variants of a larger in-file algorithm.

## Dependencies

The file depends on perf's event JSON schema, Goldmont core PMU model matching, and the Goldmont hardware definitions for divider-busy cycles, floating-point assists, machine clears, and retired divide uops.

## Integration points

These aliases integrate with perf's Goldmont core event set and are used alongside pipeline, counter, and general core events when investigating workloads with slow divides, assist-heavy floating-point instructions, or speculation recovery caused by FP assists. They complement broader retired-uop and machine-clear events by isolating the floating-point-specific cases.

## Risks

`CYCLES_DIV_BUSY.FPDIV` is a cycle event, while `UOPS_RETIRED.FPDIV` is an occurrence/uop retirement event; comparing them directly without normalization can be misleading. `MACHINE_CLEARS.FP_ASSIST` only captures assists that trigger machine clears and is not a complete count of every floating-point assist cost. PEBS availability can vary by mode and perf support, so precise sampling expectations should be tested on target hardware.

## Test/build signals

Structural validation should parse the JSON and confirm three event objects with `EventName`, `EventCode`, and `UMask`. Build validation is successful perf PMU table generation. Runtime validation should check `perf list` for the three aliases and run `perf stat` or `perf record` on divide-heavy and FP-assist-prone workloads on Goldmont hardware.
