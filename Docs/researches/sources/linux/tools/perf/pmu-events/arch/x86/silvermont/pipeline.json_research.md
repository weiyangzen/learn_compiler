# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/pipeline.json

## Purpose

This JSON file defines Silvermont pipeline, branch, clock, retirement, stall, and machine-clear PMU aliases for perf. It contains 34 core events covering retired branches and branch mispredicts, core and reference cycles, retired instructions, divider busy cycles, machine clears, no-allocation cycles, reservation-station full stalls, and retired uops.

## Important APIs/Data Structures

The file is a JSON array of event objects. Common fields are `BriefDescription`, `Counter`, `EventName`, `SampleAfterValue`, `PublicDescription`, `EventCode`, `UMask`, and sometimes `PEBS`.

Important families include `BR_INST_RETIRED` with 10 variants, `BR_MISP_RETIRED` with six variants, `CPU_CLK_UNHALTED` with four variants, `NO_ALLOC_CYCLES` with five variants, `INST_RETIRED`, `MACHINE_CLEARS`, `RS_FULL_STALL`, `UOPS_RETIRED`, and `CYCLES_DIV_BUSY`. A few fixed or pseudo-fixed events omit `EventCode`, while most aliases list explicit event codes and unit masks.

## Control Flow

There is no executable control flow. Perf parses the JSON event objects and exposes each `EventName` as a Silvermont alias. Runtime collection programs the event code and unit mask where present, or uses the fixed-counter mapping implied by the alias for events such as selected `CPU_CLK_UNHALTED` and `INST_RETIRED` forms.

Name suffixes define branch type, mispredict type, cycle source, allocation-blocking reason, stall source, or uop class. PEBS markings indicate which retired branch or instruction events can support precise sampling.

## Dependencies

The table depends on Silvermont core PMU support for branch retirement, branch misprediction, fixed clock and instruction counters, and generic event encodings such as `0xC4`, `0xC5`, `0xCA`, `0xC3`, `0xCB`, and `0xC2`. It also depends on perf accepting entries that do not carry `EventCode` for fixed-counter aliases.

## Integration Points

These aliases form the central Silvermont pipeline event set used by `perf stat` and sampling workflows. Branch events integrate with frontend `BACLEARS`; no-allocation and reservation-station stall events help explain backend delivery issues; machine clears integrate with memory and floating-point category files; cycle and instruction events provide denominators for rates and ratios.

## Risks

Several branch aliases differ only by suffix and mask, so incorrect grouping can confuse all branches, taken branches, conditional branches, calls, returns, and indirect branches. Fixed-counter aliases without event codes require generator support and should not be treated as malformed. The two-generic-counter topology can limit simultaneous collection, especially when pairing multiple branch or stall events.

## Test/Build Signals

The file parses as valid JSON and contains 34 entries. Build validation should confirm that fixed-counter-style entries without `EventCode` are accepted and that `PEBS` fields survive generation. Runtime smoke tests should check `perf list` visibility and simple counting for `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES`, `CPU_CLK_UNHALTED.CORE`, `INST_RETIRED.ANY`, `NO_ALLOC_CYCLES.ALL`, and `UOPS_RETIRED.ALL`.
