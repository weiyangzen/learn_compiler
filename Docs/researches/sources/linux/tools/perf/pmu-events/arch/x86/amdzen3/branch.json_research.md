# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/branch.json

## Purpose
Defines nine AMD Zen 3 branch and fetch-side TLB events. The set covers L1/L2 BTB correct predictions, dynamic indirect prediction, decode redirect, aggregate L1 TLB fetch hits, and page-size-specific fetch hits for 1G, 2M, and 4K mappings.

## Important APIs/data structures
The top-level structure is a JSON array with 9 entries. 9 entries define raw PMU aliases with `EventName`; representative names include `bp_l1_btb_correct`, `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, `bp_l1_tlb_fetch_hit`, `bp_l1_tlb_fetch_hit.if1g`, `bp_l1_tlb_fetch_hit.if2m`, `bp_l1_tlb_fetch_hit.if4k`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf imports each object as a Zen 3 core PMU alias and programs the corresponding EventCode/UMask when selected.

## Dependencies
Depends on Zen 3 branch predictor and instruction-fetch TLB PMU encodings. It is structurally similar to the Zen 2 branch table, making cross-generation comparisons possible with caution.

## Integration points
Provides raw branch/fetch-TLB signals for Zen 3 perf analysis and for any higher-level branch metrics that reference these aliases.

## Risks
Branch prediction and fetch TLB hit events share the file but describe different subsystems. Cross-generation reuse should verify that Zen 3 encodings and semantics match expectations rather than relying only on name similarity.

## Test/build signals
Build checks are JSON parse and alias generation. Runtime smoke tests should confirm bp_l1_btb_correct, bp_l2_btb_correct, bp_dyn_ind_pred, bp_de_redirect, and page-size fetch-hit aliases on Zen 3 hardware.
