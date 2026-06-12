# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/pipeline.json

## Purpose

`pipeline.json` is the Arrow Lake pipeline event table for Linux `perf`. It defines 306 raw core PMU events that describe arithmetic activity, branch retirement and misprediction, clock and instruction retirement, load blocking, machine clears, top-down pipeline slots, uop dispatch/execution/retirement, and related stall behavior.

The file is data, not executable code. Its job is to let the perf pmu-events generator expose Arrow Lake pipeline counters through stable event names such as `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.COND`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN_FE_BOUND.ALL_P`, and `UOPS_RETIRED.ALL`.

## Important APIs and Data Structures

The top-level structure is a JSON array of event dictionaries. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `SampleAfterValue`, and `Unit`. Additional scheduling and hardware qualifier fields include `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, `MSRValue`, `PublicDescription`, `Errata`, and `Deprecated`.

The `Unit` field is central for Arrow Lake because this table spans three PMU units: 108 `cpu_atom` events, 127 `cpu_core` events, and 71 `cpu_lowpower` events. Many public event names repeat across units while carrying different event encodings. For example, `BR_INST_RETIRED.COND` appears for `cpu_atom`, `cpu_core`, and `cpu_lowpower`, with unit-specific masks.

Important event families include `BR_INST_RETIRED` and `BR_MISP_RETIRED` for branch accounting, `TOPDOWN_FE_BOUND`, `TOPDOWN_BE_BOUND`, `TOPDOWN_BAD_SPECULATION`, and `TOPDOWN_RETIRING` for top-down slots, `CPU_CLK_UNHALTED` and `INST_RETIRED` for base normalization counters, and `UOPS_*` events for pipeline throughput.

## Control Flow

There is no runtime control flow inside the JSON. Perf's build and runtime path supplies the behavior:

1. The pmu-events tooling parses the JSON array during perf table generation.
2. Each dictionary becomes an event descriptor keyed by PMU unit and `EventName`.
3. At runtime, `perf list` and event parser lookups resolve user-facing names to the encoded event selector fields.
4. Perf schedules the event on a compatible Arrow Lake PMU, applying counter masks, edge/invert modifiers, fixed-counter aliases, or MSR qualifiers when present.
5. Collected counts feed direct `perf stat` output and higher-level Arrow Lake metric formulas in neighboring metric files.

## Dependencies

The file depends on the perf pmu-events JSON schema and on perf's x86 PMU encoding logic for fields such as `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue`.

It also depends on correct Arrow Lake PMU unit discovery. Events scoped to `cpu_atom`, `cpu_core`, and `cpu_lowpower` must only be offered or scheduled against matching hardware units. Higher-level metric JSON files depend on these event spellings when they reference branch, top-down, cycle, and uop events.

## Integration Points

This table integrates with `tools/perf/pmu-events` generation, `perf list`, `perf stat -e`, and metric expressions that refer to raw event names. The repeated names across `cpu_atom`, `cpu_core`, and `cpu_lowpower` are an integration contract for hybrid Arrow Lake support: the public name can be familiar, but the PMU unit controls the actual encoding.

The table also carries compatibility metadata. Five entries are marked deprecated, including aliases such as `LOAD_HIT_PREFETCH.HW_PF`, `MACHINE_CLEARS.SLOW`, and `TOPDOWN_FE_BOUND.ITLB`. Several low-power branch events carry Arrow Lake errata tags such as `ARL010` and `ARL011`, which are important for user-facing accuracy notes.

## Risks

The highest risk is unit/encoding mismatch. Reused event names are not always identical across `cpu_atom`, `cpu_core`, and `cpu_lowpower`; using the wrong unit can collect a different hardware signal or fail to schedule.

Deprecated aliases can preserve compatibility but may mislead new metric definitions if they are used instead of the preferred event names. Errata-tagged branch events require careful documentation because counts can be hardware-revision sensitive.

Top-down events are especially sensitive because metric formulas often divide by slot or cycle denominators. A wrong `UMask`, `CounterMask`, or unit assignment can distort an entire top-down bottleneck tree.

## Test and Build Signals

Useful validation is schema and integration oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/pipeline.json` reports 306 entries.
- The observed unit split is 108 `cpu_atom`, 127 `cpu_core`, and 71 `cpu_lowpower` events.
- The file contains expected pipeline families including `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `TOPDOWN_*`, and `UOPS_*`.
- Perf build generation should catch malformed JSON, invalid field types, and duplicate definitions that cannot be disambiguated by unit.
- Runtime smoke tests on matching hardware would include `perf list` visibility and `perf stat -e cpu_core/BR_INST_RETIRED.ALL_BRANCHES/`, or equivalent unit-qualified forms for available Arrow Lake PMUs.
