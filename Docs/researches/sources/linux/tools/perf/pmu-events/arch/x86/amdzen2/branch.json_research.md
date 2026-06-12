# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/branch.json

## Purpose
Defines nine AMD Zen 2 branch and fetch-side TLB events. It includes the Zen 1-style BTB, indirect prediction, redirect, and fetch-hit events plus page-size-specific L1 TLB fetch-hit variants for 1G, 2M, and 4K pages.

## Important APIs/data structures
The top-level structure is a JSON array with 9 entries. 9 entries define raw PMU aliases with `EventName`; representative names include `bp_l1_btb_correct`, `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, `bp_l1_tlb_fetch_hit`, `bp_l1_tlb_fetch_hit.if1g`, `bp_l1_tlb_fetch_hit.if2m`, `bp_l1_tlb_fetch_hit.if4k`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf loads the aliases as core PMU events. Runtime selection programs EventCode/UMask combinations for branch prediction or fetch TLB hit classification.

## Dependencies
Depends on Zen 2 branch predictor and instruction-fetch TLB PMU encodings. It shares naming patterns with Zen 1 and Zen 3 branch files but has the Zen 2 event set.

## Integration points
Provides branch predictor visibility and fetch TLB page-size breakdown for Zen 2 perf analysis and supports recommended branch metrics through related retired branch counters.

## Risks
Fetch TLB hit page-size variants are not branch prediction outcomes, even though they live in branch.json. Users should separate predictor correctness from fetch translation behavior.

## Test/build signals
JSON parsing and alias visibility are build/runtime checks. Page-size-specific smoke tests need workloads or environments that exercise 4K, 2M, or 1G instruction mappings.
