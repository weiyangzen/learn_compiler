# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/pipeline.json

## Purpose
This file defines Granite Rapids core pipeline PMU events for perf. It covers execution, retirement, branch prediction, top-down slot accounting, stalls, uop flow, clocks, assists, machine clears, integer vector retirement, and selected load/store blocking signals.

The file contains 125 raw event records. Unlike metric formula files, these entries expose direct event encodings through `EventName`, `EventCode`, `UMask`, counter constraints, and optional PEBS retirement-latency metadata.

## Important APIs/data structures
The top-level data structure is a JSON array of event records using the perf pmu-events schema. Important fields include:

- `EventName`: stable alias such as `BR_MISP_RETIRED.COND_TAKEN_COST`, `TOPDOWN.SLOTS`, `UOPS_EXECUTED.THREAD`, or `CPU_CLK_UNHALTED.THREAD`.
- `EventCode` and `UMask`: core PMU selector fields. Some architectural-style records omit `UMask` when the event code alone identifies the event.
- `Counter`: eligible programmable counters, usually `0,1,2,3,4,5,6,7`.
- `CounterMask`, `Invert`, and `EdgeDetect`: threshold or edge semantics for cycle and occupancy-style events.
- `SampleAfterValue`: default period for sampling.
- `PublicDescription` and `BriefDescription`: user-facing descriptions.
- `RetirementLatencyMin`, `RetirementLatencyMean`, and `RetirementLatencyMax`: present on selected precise branch-misprediction cost events.

Major event families include `ARITH`, `ASSISTS`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `INST_RETIRED`, `INT_MISC`, `INT_VEC_RETIRED`, `LD_BLOCKS`, `LSD`, `MACHINE_CLEARS`, `RESOURCE_STALLS`, `RS`, `TOPDOWN`, `UOPS_DECODED`, `UOPS_DISPATCHED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control flow
The file has no local runtime control flow. The operational flow is data driven:

1. The pmu-events generator parses all 125 JSON objects.
2. Generated perf tables preserve event names, encodings, counter restrictions, sample periods, descriptions, and optional precise-event metadata.
3. At runtime, perf resolves a user-selected Granite Rapids event alias.
4. The perf core programs the selected counter with the event code, unit mask, and qualifier fields.
5. Counts, samples, or PEBS records are interpreted by the user or by higher-level metric groups.

Within the data, control relationships are expressed by naming and shared encodings. For example, `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*` split branch retirement into conditional, taken, indirect, call, return, and cost variants. `TOPDOWN.*` events expose slot categories that higher-level analysis can combine into pipeline bottleneck views. `UOPS_DISPATCHED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*` describe different stages of uop flow through the core.

## Dependencies
This file depends on Linux perf's pmu-events JSON schema and on Granite Rapids core PMU hardware semantics. It assumes perf understands Intel core event programming, including unit masks, counter masks, inversion, edge detect, fixed or distributed clock events, and PEBS-related retirement-latency annotations.

The event names are also dependencies for other Granite Rapids files and user workflows. Metric files, scripts, and perf command lines can reference these raw aliases, so renaming an event or changing a suffix can break higher-level analysis even when JSON syntax remains valid.

## Integration points
The file integrates with the generated Granite Rapids event database consumed by `perf list`, `perf stat`, and `perf record`. It supplies raw pipeline events that can be used directly or as ingredients for top-down, branch, stall, and uop-throughput metrics.

Several events are integration points with precise sampling. Branch misprediction cost events describe use of the PEBS `Retire_Latency` field and fire on the instruction following the mispredicted branch. Clock and top-down events integrate with slot accounting and can anchor ratios against elapsed core activity.

The file also complements `other.json`: both include assist-related event code `0xc1`, but `pipeline.json` provides the broader `ASSISTS.ANY` event while `other.json` breaks out additional miscellaneous assist and trap cases.

## Risks
The largest risk is semantic mismatch between the JSON metadata and Granite Rapids hardware. A wrong `UMask`, `CounterMask`, `Invert`, or `EdgeDetect` value can produce a schedulable perf event with misleading counts.

Branch cost events carry precise-event semantics and retirement-latency statistics. If perf or the hardware does not provide the expected PEBS latency field, users may collect samples but misinterpret the cost data.

Some event families use closely related names that differ only by suffix, such as `_TAKEN`, `_NTAKEN`, `_COST`, `THREAD`, and `THREAD_P`. This is useful for perf discoverability but raises maintenance risk when adding or editing entries.

Counter availability must be respected. Most entries can use all eight programmable counters, but any restricted or special event must keep its `Counter` and qualifier fields aligned with hardware scheduling rules.

## Test/build signals
Useful validation signals are:

- The file parses as a JSON array with 125 unique event names.
- Known family counts remain coherent, including 9 `BR_INST_RETIRED` events, 16 `BR_MISP_RETIRED` events, 12 `CPU_CLK_UNHALTED` events, 6 `TOPDOWN` events, 7 `UOPS_DISPATCHED` events, 12 `UOPS_EXECUTED` events, and 5 `UOPS_RETIRED` events.
- `PublicDescription` is present on 98 records, `CounterMask` on 28 records, and retirement-latency metadata on 5 records.
- Perf pmu-events generation should complete without schema errors.
- On Granite Rapids hardware, `perf list` should show the aliases, and representative events from branch, top-down, uop, and clock families should schedule successfully.

There are no local functions to unit test. Build confidence comes from JSON/schema validation, generated table checks, expression resolution for any metrics that reference these names, and runtime scheduling on matching PMU hardware.
