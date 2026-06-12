# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/branch.json

## Purpose
Defines five AMD Zen 1 branch and instruction-fetch TLB prediction events, including L1/L2 BTB correct predictions, dynamic indirect prediction, decode redirect, and L1 TLB fetch hit.

## Important APIs/data structures
The top-level structure is a JSON array with 5 entries. 5 entries define raw PMU aliases with `EventName`; representative names include `bp_l1_btb_correct`, `bp_l2_btb_correct`, `bp_dyn_ind_pred`, `bp_de_redirect`, `bp_l1_tlb_fetch_hit`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`.

## Control flow
Perf imports the event objects as aliases and programs the Zen core PMU with the supplied EventCode and UMask where present.

## Dependencies
Depends on AMD Zen 1 branch predictor and fetch-side TLB PMU encodings. Names use AMD-family lower-case aliases rather than Intel-style dotted uppercase names.

## Integration points
Provides direct branch-prediction counters for Zen 1 and supports recommended branch metrics through related core events in recommended.json.

## Risks
The small event set is not a complete branch-retirement model. Tooling must preserve AMD naming and not assume Intel event naming conventions.

## Test/build signals
JSON validation and perf list visibility on Zen 1 are the core signals. Runtime tests can use branch-heavy workloads to exercise BTB and redirect counters.
