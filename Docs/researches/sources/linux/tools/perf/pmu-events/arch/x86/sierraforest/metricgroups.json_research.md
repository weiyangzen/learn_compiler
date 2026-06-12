# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/metricgroups.json

## Purpose

This file defines display metadata for Sierra Forest perf metric groups. Unlike the event files in the same directory, it is a JSON object that maps metric group identifiers to human-readable descriptions. The groups cover top-down analysis levels, frontend/backend/resource subgroups, FLOPS, power, memory execution, load/store miss behavior, and summary groupings.

## Important APIs/data structures

The top-level structure is an object with string keys and string descriptions. Important keys include `Flops`, `Ifetch`, `Load_Store_Miss`, `Mem_Exec`, `Power`, `Summary`, `TopdownL1`, `TopdownL2`, `TopdownL3`, `tma_L1_group`, `tma_L2_group`, `tma_L3_group`, and more specific `tma_*_group` names. These keys are referenced by metric definitions elsewhere in the Sierra Forest pmu-events data.

## Control flow

The file has no executable control flow. Perf's metric parsing path reads the object as lookup metadata for metric group names. When users list or request metrics by group, perf can display these descriptions and associate related metrics under stable categories.

## Dependencies

The file depends on metric definitions in the Sierra Forest event set using the same group names. It also depends on perf's metric parser treating `metricgroups.json` as a mapping object, not an event array. The descriptions reference the top-down microarchitecture analysis taxonomy used by Intel perf metrics.

## Integration points

Integration points include `perf list --metricgroups`, `perf list --metrics`, and `perf stat -M` workflows where group names help users discover or select related metrics. The group names connect human-facing metric categories to the lower-level PMU events defined in nearby JSON files.

## Risks

Group-name drift is the main risk: if a metric references a group not present here, discovery output becomes less useful; if a key is renamed here without updating metrics, users may lose familiar grouping. Because the values are descriptions rather than formulas, stale wording can mislead users even when metric computation remains correct.

## Test/build signals

Build-time signals are valid JSON object syntax and successful perf metric processing. Runtime signals include the expected group names appearing in perf metric listings for Sierra Forest. A useful check is that metrics referencing top-down and `tma_*` groups resolve to these display descriptions without parser warnings.
