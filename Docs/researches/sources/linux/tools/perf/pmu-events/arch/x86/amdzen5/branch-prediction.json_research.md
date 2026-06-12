# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/branch-prediction.json

## Purpose

This file defines Zen 5 branch-prediction and instruction-side translation events for perf. It covers L1 and L2 instruction TLB hit/miss behavior, L2 branch target buffer corrections, dynamic indirect prediction, decoder/dispatch redirects, and branch-predictor redirects caused by resyncs or mispredicts.

## Important APIs/Data Structures

The file is a JSON array of PMU event descriptors. Entries use `EventName`, `EventCode`, `BriefDescription`, and optional `UMask` fields. Important event families include `bp_l1_tlb_miss_l2_tlb_miss.*` for page-size-specific instruction TLB misses, `bp_l1_tlb_fetch_hit.*` for L1 ITLB hits, and `bp_redirects.*` for predictor redirect causes. Single-entry events such as `bp_l2_btb_correct`, `bp_dyn_ind_pred`, and `bp_de_redirect` expose branch predictor correction and redirect activity.

## Control Flow

The file is declarative. During the perf build, pmu-events tooling parses each descriptor and emits event aliases for the Zen 5 x86 PMU table. At runtime, `perf list` exposes those aliases, and `perf stat` or related commands translate a selected alias into the encoded event and unit-mask values programmed into the CPU PMU.

## Dependencies

The descriptors depend on Zen 5 PMU event encodings for the branch prediction and instruction-fetch path. They follow the same pmu-events schema used by neighboring Zen 5 JSON files, so generated tables depend on valid JSON, stable field names, unique event aliases, and unit masks that match the hardware reference.

## Integration Points

This file integrates with the x86 AMD Zen 5 event map consumed by Linux perf. Its aliases can be used directly by users and can also serve as inputs to higher-level metrics in Zen 5 recommended or pipeline files, especially metrics about instruction TLB pressure, branch predictor redirects, and frontend speculation quality.

## Risks

Several events are closely related masks under the same event code, so page-size masks and aggregate masks must remain consistent. `bp_redirects.all` omits an explicit `UMask` while sibling redirect events use masks, so tooling and reviewers must preserve the intended raw encoding. Speculative predictor events can also be misinterpreted as retired behavior unless descriptions and derived metrics keep that distinction clear.

## Test/Build Signals

Signals include JSON parsing success, generated pmu-events tables, `perf list` showing the Zen 5 branch-prediction aliases, and `perf stat` accepting representative events such as `bp_l1_tlb_miss_l2_tlb_miss.all`, `bp_l1_tlb_fetch_hit.all`, `bp_dyn_ind_pred`, and `bp_redirects.all` on matching Zen 5 hardware.
