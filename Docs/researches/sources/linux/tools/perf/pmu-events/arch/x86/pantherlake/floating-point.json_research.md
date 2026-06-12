# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/floating-point.json

## Purpose

This file defines Panther Lake perf PMU events for floating-point arithmetic, vector execution, floating-point assists, and floating-point retirement. It contains 40 event descriptors covering both `cpu_core` and `cpu_atom` PMUs.

## Important APIs and Data Structures

The file is a JSON array of event objects with the standard perf fields `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `SampleAfterValue`, and descriptions. Some events use `CounterMask`, notably `ARITH.FPDIV_ACTIVE`, to count busy cycles rather than simple occurrences.

Key families include `ARITH` divider activity and occupancy, `ASSISTS` for FP and SSE/AVX mix assists, `FP_ARITH_DISPATCHED` for core vector-port dispatch, `FP_ARITH_OPS_RETIRED` for scalar and vector operation categories, `FP_FLOPS_RETIRED` and `FP_INST_RETIRED` for atom retired FP accounting, `FP_VINT_UOPS_EXECUTED` for atom vector/FP execution ports, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`.

## Control Flow

There is no code path inside the file. Perf reads each descriptor and turns user-facing event names into hardware event selectors. Some event names, such as `ARITH.FPDIV_ACTIVE`, appear for both `cpu_atom` and `cpu_core` with different encodings, so the active PMU unit determines which descriptor is used.

## Dependencies

The file depends on the Panther Lake PMU event encoding for FP and vector facilities. Many core FP arithmetic retired events document DAZ and FTZ MXCSR requirements for meaningful counting. Atom events reference PDIST counter availability in descriptions, so PEBS/precise-distribution support is an implicit hardware dependency even though no `Data_LA` or MSR filter fields appear in this file.

## Integration Points

The descriptors integrate with perf's event lookup and sampling paths. They support common workflows such as counting scalar versus packed FP work, estimating vector width usage, identifying divide pressure, and detecting assist-heavy code paths. They also combine with counter metadata from `counter.json` and with core/atom unit selection in Panther Lake hybrid systems.

## Risks

FP operation events can be misinterpreted as instruction counts when some packed or FMA/DPP instructions intentionally count multiple operations. The same event name can have different core and atom encodings. Some descriptions mention required MXCSR DAZ/FTZ settings, and missing those settings can skew denormal-related measurements. Port-dispatch events are core-specific while FP instruction retired and FP flops events are atom-specific, so cross-PMU comparisons require care.

## Test and Build Signals

Valid JSON parsing and successful perf pmu-events generation are baseline signals. `perf list` should show the FP event families for Panther Lake. Runtime smoke tests should include one core event such as `FP_ARITH_OPS_RETIRED.SCALAR`, one atom event such as `FP_FLOPS_RETIRED.ALL`, and a divide activity event to confirm unit-specific descriptor selection.
