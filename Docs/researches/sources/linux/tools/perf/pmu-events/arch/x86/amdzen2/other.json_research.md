# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/other.json

## Purpose
Defines 19 AMD Zen 2 miscellaneous decode, dispatch, op-cache, and token-stall events. It includes decoder/op-cache dispatch source splits and resource stalls for FP, branch, retire, AGSQ, ALU, and ALSQ resources.

## Important APIs/data structures
The top-level structure is a JSON array with 19 entries. 19 entries define raw PMU aliases with `EventName`; representative names include `de_dis_uop_queue_empty_di0`, `de_dis_uops_from_decoder`, `de_dis_uops_from_decoder.opcache_dispatched`, `de_dis_uops_from_decoder.decoder_dispatched`, `de_dis_dispatch_token_stalls1.fp_misc_rsrc_stall`, `de_dis_dispatch_token_stalls1.fp_sch_rsrc_stall`, `de_dis_dispatch_token_stalls1.fp_reg_file_rsrc_stall`, `de_dis_dispatch_token_stalls1.taken_branch_buffer_rsrc_stall`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `UMask`.

## Control flow
Perf imports these as raw core PMU aliases. At runtime they provide counters for dispatch-source and resource-token bottlenecks not placed in core, cache, or memory files.

## Dependencies
Depends on Zen 2 decode/dispatch PMU encodings. Some names extend the Zen 1 other.json set with de_dis_uops_from_decoder and token_stalls1 variants.

## Integration points
Useful for diagnosing frontend dispatch source and backend resource-token pressure alongside core dispatch-stall counters.

## Risks
The counters are specialized and easy to mislabel as generic stalls. Decoder-dispatched versus opcache-dispatched uops should be treated as source categories, not independent total work measures unless masks are understood.

## Test/build signals
JSON parse and perf list visibility are the main checks. Runtime workloads with decoder pressure and FP/branch resource pressure can validate representative de_dis_* aliases.
