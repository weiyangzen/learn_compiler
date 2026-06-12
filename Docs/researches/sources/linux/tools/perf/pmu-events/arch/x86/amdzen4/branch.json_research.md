# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/branch.json

## Purpose

This file defines Zen 4 branch prediction and retired branch PMU events for perf. It exposes branch predictor correction and redirect events, retired branch counts, taken branches, far transfers, near returns, indirect branches, conditional branches, and several misprediction classes.

## Important APIs/Data Structures

The file is a JSON array of core PMU event descriptors. Its entries primarily use `EventName`, `EventCode`, and `BriefDescription`. Important names include `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, `ex_ret_brn`, `ex_ret_brn_misp`, `ex_ret_brn_tkn`, `ex_ret_brn_tkn_misp`, `ex_ret_near_ret_mispred`, and `ex_ret_uncond_brnch_instr_mispred`.

## Control Flow

The descriptors are consumed by perf's pmu-events generator. Generated aliases let users request branch events by name, after which perf programs the core PMU with the matching event code during a profiling session.

## Dependencies

The file depends on AMD Zen 4 branch PMU encodings and perf's event JSON schema. Zen 4 recommended metrics can depend on these events for branch misprediction ratios and bad-speculation analysis.

## Integration Points

The file integrates with the Zen 4 x86 PMU event map and complements `core.json`, `other.json`, and `pipeline.json`. Pipeline metrics use retired branch misprediction and restart data to divide bad speculation into branch and restart components.

## Risks

Several counters distinguish speculative predictor actions from retired architectural branch outcomes. Treating speculative predictor corrections as retired mispredictions would be incorrect. Far control transfers are explicitly not subject to branch prediction, so mixing them into prediction accuracy formulas needs care.

## Test/Build Signals

Signals include valid JSON, successful pmu-events generation, `perf list` showing branch aliases for Zen 4, and `perf stat` counts that react to conditional, indirect, return-heavy, and misprediction-heavy benchmarks on Zen 4 hardware.
