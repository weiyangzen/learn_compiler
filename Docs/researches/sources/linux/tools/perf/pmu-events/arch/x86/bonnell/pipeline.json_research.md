# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/pipeline.json

## Purpose

`pipeline.json` defines 45 Bonnell pipeline events for perf. It covers branch decode and retirement, branch misprediction classes, unhalted clocks, divider and multiplier activity, instruction and uop retirement, machine clears, reissue causes, resource stalls, and store-forwarding behavior.

The file supplies raw pipeline counters for instruction-flow and execution bottleneck analysis on Bonnell.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `SampleAfterValue`, and optional `PEBS`.

Important families include `BR_INST_RETIRED`, `BR_INST_TYPE_RETIRED`, `BR_MISSP_TYPE_RETIRED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `UOPS_RETIRED`, `REISSUE`, `DIV`, `MUL`, `RESOURCE_STALLS`, and `STORE_FORWARDS`.

Two entries carry PEBS metadata: `BR_INST_RETIRED.MISPRED` and `INST_RETIRED.ANY_P`.

## Control Flow

The JSON contains no executable logic. Perf generation turns each dictionary into a Bonnell event alias. Runtime collection programs the selected event selector and mask on a compatible counter. PEBS metadata can affect precise sampling support for marked retired events.

## Dependencies

The file depends on the Bonnell PMU encoding model and perf's event alias and PEBS handling. It also depends on the counter inventory in `counter.json`, especially the two generic programmable counters.

Branch and retirement metrics outside this file depend on stable event names such as `BR_INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.CORE`, `INST_RETIRED.ANY`, and `UOPS_RETIRED.ANY`.

## Integration Points

This table integrates with `perf list`, `perf stat`, and sampling workflows. It is the main Bonnell source for base normalization counters and branch/pipeline behavior.

It also complements `frontend.json`: front-end events explain fetch/decode stalls, while this file observes retirement, misprediction, execution unit activity, and broader pipeline disruption.

## Risks

PEBS metadata must be accurate for precise sampling. Counting may appear to work even if sampling semantics are wrong.

Branch event names contain several close variants: predicted versus mispredicted, taken versus not taken, type-retired versus all-retired. Mask or description drift can lead to incorrect branch-rate calculations.

Base counters such as `CPU_CLK_UNHALTED.*` and `INST_RETIRED.*` are often used as denominators. Errors in these entries can contaminate many derived analyses.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/pipeline.json` reports 45 entries.
- Expected families include `BR_INST_RETIRED`, `BR_MISSP_TYPE_RETIRED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, and `UOPS_RETIRED`.
- Two entries carry `PEBS` metadata.
- Perf generation should expose all event aliases and preserve PEBS fields.
- Runtime smoke tests should collect `CPU_CLK_UNHALTED.CORE`, `INST_RETIRED.ANY`, and a representative branch event on Bonnell hardware.
