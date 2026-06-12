# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/pipeline.json

## Purpose

This file defines Meteor Lake core pipeline performance monitoring events for Linux `perf`. It is a JSON event table, not executable code. Its purpose is to let perf expose named events for arithmetic divider activity, branch retirement and misprediction, clocks, cycle activity, execution-port pressure, retired instructions and uops, machine clears, load blocks, top-down analysis slots, and related pipeline behavior on Meteor Lake hybrid CPUs.

The file contains 201 event records. The records are split across `cpu_core` and `cpu_atom` units, which is central to Meteor Lake because the same logical event name can have different encodings, counter availability, sample periods, or descriptions on the core and atom PMUs.

## Important APIs/Data Structures

The primary data structure is an array of event objects consumed by perf's PMU event tooling. Important fields include:

- `EventName`: the public perf event alias, such as `BR_INST_RETIRED.ALL_BRANCHES`, `TOPDOWN_FE_BOUND.ITLB_MISS`, or `UOPS_RETIRED.SLOTS`.
- `EventCode` and `UMask`: the hardware selector encoding programmed into the PMU.
- `Unit`: the PMU namespace, either `cpu_core` or `cpu_atom`.
- `Counter`: programmable counter eligibility, usually a comma-separated counter list.
- `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue`: optional encoding qualifiers for threshold, edge, inverted, or MSR-assisted events.
- `SampleAfterValue`: default sampling period used by perf.
- `BriefDescription` and `PublicDescription`: text shown by perf list/help output.
- `Errata` and `Deprecated`: metadata that should affect user trust or event selection.

Event-name families include `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `INST_RETIRED`, `MACHINE_CLEARS`, `TOPDOWN_*`, `UOPS_*`, and several smaller groups.

## Control Flow

There is no runtime control flow inside the file. The effective flow is data driven:

1. Perf's pmu-events build tooling parses the JSON array.
2. Each object becomes a named event entry for the matching Meteor Lake CPU model and `Unit`.
3. At runtime, `perf list` displays the aliases and descriptions.
4. `perf stat` or `perf record` resolves a requested alias to the `EventCode`, `UMask`, counter constraints, and optional qualifiers.
5. The kernel perf PMU driver programs the appropriate core or atom PMU based on CPU type and event unit.

Duplicate `EventName` values are intentional where `cpu_core` and `cpu_atom` require different encodings.

## Dependencies

This file depends on the perf pmu-events JSON schema and on the architecture/model mapping that selects the `arch/x86/meteorlake` directory for compatible CPUs. It also depends on x86 PMU support for hybrid units named `cpu_core` and `cpu_atom`. Events with MSR qualifiers depend on perf preserving `MSRIndex` and `MSRValue` during generated-table creation.

## Integration Points

The file integrates with:

- Perf's generated event tables built from `tools/perf/pmu-events`.
- `perf list`, which exposes these names and descriptions to users.
- `perf stat` and `perf record`, which use the encodings and sampling periods.
- Top-down analysis and metrics that may refer to `TOPDOWN_*`, `UOPS_*`, clock, branch, and stall aliases.
- Hybrid PMU selection logic that distinguishes `cpu_core` from `cpu_atom`.

## Risks

The main risk is incorrect hybrid mapping: a valid `cpu_core` encoding can be wrong on `cpu_atom`, and duplicate names must not be collapsed without considering `Unit`. Errata-tagged events such as some retired branch events require caution in derived metrics. Deprecated aliases, including the old indirect-call atom event, should remain for compatibility but should not be preferred in new metrics. Events with counter masks or MSR fields are more fragile because dropping a qualifier changes the measured condition.

## Test/Build Signals

Useful validation signals are JSON parse success, successful perf pmu-events table generation, and presence of the expected aliases in `perf list` on a Meteor Lake-capable build. Runtime smoke tests can compare `perf stat -e` behavior for representative `cpu_core` and `cpu_atom` events, especially duplicate aliases such as `ARITH.DIV_ACTIVE`, branch events, and `CPU_CLK_UNHALTED.*`. Metric tests should verify that top-down and uop events still resolve after generated-table changes.
