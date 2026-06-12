# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/floating-point.json

## Purpose

This file defines Meteor Lake floating-point and vector arithmetic PMU events for perf. It covers floating-point divide activity, FP assists, SSE/AVX mix assists, FP arithmetic dispatch ports, retired FP arithmetic instructions by width and precision, atom FP flop counters, atom FP instruction counters, FP/vector store-data uops, FP-assist machine clears, and retired FP divide uops.

The file supports performance analysis of scalar and vector floating-point workloads on Meteor Lake hybrid PMUs.

## Important APIs/data structures

The file is a JSON array of 32 event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, `PublicDescription`, `SampleAfterValue`, and sometimes `CounterMask` or `Deprecated`.

Important families include `ARITH.FPDIV_ACTIVE` for both `cpu_atom` and `cpu_core`; `ASSISTS.FP` and `ASSISTS.SSE_AVX_MIX`; `FP_ARITH_DISPATCHED.PORT_0`, `PORT_1`, `PORT_5`, and their `V0`, `V1`, `V2` aliases; `FP_ARITH_INST_RETIRED.*` for scalar, vector, 128-bit, 256-bit, single, double, and combined `4_FLOPS` classes; `FP_FLOPS_RETIRED.*` on atom; `FP_INST_RETIRED.*` on atom; `FP_VINT_UOPS_EXECUTED.STD`; `MACHINE_CLEARS.FP_ASSIST`; and `UOPS_RETIRED.FPDIV`.

Several atom FP flop names are aliases or deprecated aliases, including `FP_FLOPS_RETIRED.DP` and `FP_FLOPS_RETIRED.SP`.

## Control flow

There is no runtime control flow in the JSON. Perf parses each event object, emits event metadata, and programs the appropriate PMU fields when a user selects an event. The `Unit` field controls whether an event applies to the core or atom PMU.

The practical data flow is hierarchical: divide-active and assist events identify expensive FP behavior, dispatch events identify execution-port use, retired arithmetic events identify FP operation mix, and atom-specific flop/instruction events provide additional breakdowns for atom cores.

## Dependencies

The file depends on Meteor Lake raw PMU encodings and perf's hybrid PMU support. It also depends on perf preserving alias names and deprecation markers. The retired FP arithmetic descriptions mention that DAZ and FTZ flags in `MXCSR` need to be set when using these events; that is a workload/runtime dependency for reliable interpretation rather than a JSON dependency.

The distinction between `cpu_core` and `cpu_atom` is central. Some capabilities exist only on one PMU unit, and `ARITH.FPDIV_ACTIVE` appears for both with different raw encodings.

## Integration points

The events integrate with `perf list`, `perf stat`, sampling configuration through `SampleAfterValue`, and higher-level floating-point throughput or FLOP-rate metrics. The `FP_ARITH_INST_RETIRED.*` family can feed FLOP estimates by width and precision. The assist and machine-clear events connect FP arithmetic analysis to exception-like slow paths and pipeline recovery costs.

Dispatch-port aliases integrate with port-utilization analysis for vector floating-point execution on core PMUs. Atom-specific `FP_FLOPS_RETIRED.*` and `FP_INST_RETIRED.*` events integrate with atom-core workload characterization.

## Risks

The main risk is overinterpreting retired instruction counts as exact mathematical FLOPs. Several descriptions state that some instructions count twice and that each count may represent a different number of element operations depending on width and precision. Derived FLOP metrics must apply the correct weights.

Another risk is alias and deprecation handling. `FP_ARITH_DISPATCHED.PORT_*` and `V*` names refer to the same underlying masks, and deprecated atom names remain present for compatibility. The `MXCSR` DAZ/FTZ requirement is also a measurement risk: if the runtime environment does not meet it, users may misread event reliability.

## Test/build signals

Useful validation includes JSON parsing, perf PMU table generation, and `perf list` showing the Meteor Lake floating-point events. Hardware validation can use scalar FP, packed 128-bit, packed 256-bit, FP divide, and SSE/AVX transition workloads to check that the corresponding event families increase as expected.

For this work item, `jq` parsed the file and reported 32 event objects.
