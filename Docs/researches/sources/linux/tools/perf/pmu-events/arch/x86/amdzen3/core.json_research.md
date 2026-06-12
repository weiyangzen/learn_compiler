# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/core.json

## Purpose

This file defines Zen 3 core execution PMU events for perf. It focuses on retired instructions and ops, retired branch classes, branch misprediction variants, divider activity, MMX/FP retirement, and tagged IBS op classifications.

## Important APIs/Data Structures

The data structure is a JSON array of event descriptors. Fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, and sometimes `PublicDescription`. Important names include `ex_ret_instr`, `ex_ret_ops`, `ex_ret_brn`, `ex_ret_brn_misp`, `ex_ret_brn_tkn`, `ex_ret_near_ret`, `ex_ret_brn_ind_misp`, `ex_div_busy`, `ex_div_count`, `ex_ret_mmx_fp_instr.*`, and `ex_tagged_ibs_ops.*`.

## Control Flow

The file is declarative. Perf's event build path consumes the JSON entries, emits compiled event tables, and later resolves a user-selected event name into the corresponding event code and mask. Branch and retirement counters are then programmed by the kernel PMU driver during perf sessions.

## Dependencies

The entries depend on AMD Zen 3 core PMU encodings and on perf's standard pmu-events schema. Metrics in recommended and pipeline-style files can use these names as formula inputs, especially `ex_ret_ops`, `ex_ret_instr`, and branch misprediction events.

## Integration Points

These events are core inputs for top-level performance analysis. They integrate with perf list output, event aliases, derived metrics for branch misprediction ratio, macro-op retirement, and any analysis that compares retired work against frontend or backend stall events.

## Risks

Branch events have similar names but different semantics, such as retired branch, taken branch, near return, indirect branch, and direction mismatch. Mislabeling or using the wrong event in a metric can produce plausible but incorrect ratios. Events with no `UMask` must remain valid as base events, while masked variants must preserve their exact mask values.

## Test/Build Signals

Signals include JSON validation, successful generated pmu-events tables, `perf list` exposing the core event aliases on Zen 3, and sanity checks where `ex_ret_instr` and `ex_ret_ops` increase during CPU workloads while branch counters respond to branch-heavy code.
