# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.c

## Purpose
This file implements TC flower hardware offload for cxgb4. It translates flow dissector matches and TC actions into `ch_filter_specification` objects, installs/removes hardware filters, tracks rules by cookie in an rhashtable, and reports filter counters back to TC.

## Important APIs/Data Structures
- `cxgb4_tc_flower_replace()`, `cxgb4_tc_flower_destroy()`, and `cxgb4_tc_flower_stats()` are the classifier entry points.
- `cxgb4_flow_rule_replace()` and `cxgb4_flow_rule_destroy()` are reusable helpers also used by other TC code.
- `cxgb4_validate_flow_actions()` and `cxgb4_process_flow_actions()` validate and translate accept, drop, redirect, mirror, VLAN, pedit, and queue actions.
- `cxgb4_process_flow_match()` maps basic, IPv4/IPv6, ports, IP TOS, VNI, and VLAN keys into filter fields.
- `struct ch_tc_flower_entry` holds filter spec, counters, cookie, rhashtable node, RCU head, lock, and filter id.
- `cxgb4_natmode_config_array` maps pedit NAT field combinations to hardware NAT modes.

## Control Flow
Replace allocates a flower entry, seeds hit counting and TC cookie, validates actions and matches, processes match/action fields, chooses hash versus LETCAM placement, allocates a filter id, and submits `__cxgb4_set_filter()`. It waits for firmware completion, stores the resulting TID, and inserts the entry into `adap->flower_tbl`.

Destroy looks up by cookie, removes the rhashtable node, deletes the hardware filter, updates hash priority tracking if needed, and frees the entry through RCU. Stats reads current hardware counters, computes deltas from stored values, updates TC stats, and maintains `last_used`. A timer/work item periodically refreshes `last_used` by scanning all flower entries.

## Dependencies
The file depends on TC action APIs for mirred, pedit, gact, and VLAN, plus flow dissector and rhashtable APIs. Driver dependencies include `cxgb4.h`, `cxgb4_filter.h`, and `cxgb4_tc_flower.h`.

## Integration Points
It is reached from cxgb4 `ndo_setup_tc` classifier dispatch. It integrates with the filter allocator/deleter, filter counter reads, adapter TID priority tracking, port ownership checks, and matchall action validation.

## Risks
Pedit/NAT support is constrained to explicit field combinations, and invalid masks or missing redirects reject offload. Hash priority tracking scans the rhashtable under `ftid_lock`, so lock ordering must remain compatible with filter paths. Stats freshness relies on the timer/work lifecycle being shut down before table destruction.

## Test/Build Signals
Useful signals include successful build with TC flower enabled, offload replace/destroy for IPv4, IPv6, VLAN, VNI, redirect, drop, queue, and pedit rules, counter deltas reported by `tc -s`, no timer work after cleanup, and expected extack messages for unsupported keys/actions.
