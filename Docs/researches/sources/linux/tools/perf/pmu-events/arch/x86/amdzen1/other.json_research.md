# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/other.json

## Purpose
Defines nine AMD Zen 1 miscellaneous events for op-cache/instruction-cache mode switches and dispatch token stalls across retire, AGSQ, ALU, ALSQ, and scheduler-related resources.

## Important APIs/data structures
The top-level structure is a JSON array with 9 entries. 9 entries define raw PMU aliases with `EventName`; representative names include `ic_oc_mode_switch.oc_ic_mode_switch`, `ic_oc_mode_switch.ic_oc_mode_switch`, `de_dis_dispatch_token_stalls0.retire_token_stall`, `de_dis_dispatch_token_stalls0.agsq_token_stall`, `de_dis_dispatch_token_stalls0.alu_token_stall`, `de_dis_dispatch_token_stalls0.alsq3_0_token_stall`, `de_dis_dispatch_token_stalls0.alsq3_token_stall`, `de_dis_dispatch_token_stalls0.alsq2_token_stall`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `UMask`.

## Control flow
Perf loads these as direct core PMU aliases. Runtime use programs counters that explain dispatch throttling and mode-switch behavior not grouped elsewhere.

## Dependencies
Depends on Zen 1 decode/dispatch token-stall PMU encodings. The events complement core decoder and dispatch-stall counters in core.json.

## Integration points
Useful for diagnosing frontend mode transitions and backend resource token pressure in perf stat experiments.

## Risks
Token-stall names are resource-specific and easy to aggregate incorrectly. The broad other category can hide these events from users looking only at core or cache files.

## Test/build signals
JSON validation and perf list visibility for ic_oc_mode_switch.* and de_dis_dispatch_token_stalls0.* are sufficient build/runtime smoke signals.
