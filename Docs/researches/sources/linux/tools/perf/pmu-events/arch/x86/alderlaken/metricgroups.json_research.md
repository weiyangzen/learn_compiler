# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/metricgroups.json

## Purpose
Defines the display descriptions for 21 Alder Lake-N metric groups. The groups document Topdown levels, TMA subgroup names, and spreadsheet-derived groupings such as Flops, Ifetch, Load_Store_Miss, Mem_Exec, Power, Summary, and load_store_bound.

## Important APIs/data structures
The file is a JSON object with 21 group-name keys. Each key maps to a short display description, for example `Flops`, `Ifetch`, and `Load_Store_Miss`. The important contract is the group-name string itself because metric entries reference it through `MetricGroup` tokens.

## Control flow
Unlike most files in this work item, this JSON is an object mapping group name to description rather than an array of event objects. Perf consumes it as metadata that annotates MetricGroup names used by adln-metrics.json.

## Dependencies
Depends on group names matching the semicolon-separated MetricGroup tokens in adln-metrics.json. There are no EventCode, UMask, EventName, MetricName, or MetricExpr entries in this file.

## Integration points
Provides human-readable grouping context for perf list and metric discovery. It is the bridge between raw MetricGroup tags and understandable categories in the Alder Lake-N metric set.

## Risks
Group-name drift is the main risk: a renamed or misspelled group here will not describe metrics that still use the old token. Tools expecting array-shaped event JSON must special-case this mapping form.

## Test/build signals
Build signals are JSON object parsing and successful association with metric groups. Runtime signals are perf list metric group descriptions appearing for Topdown and spreadsheet-derived groups.
