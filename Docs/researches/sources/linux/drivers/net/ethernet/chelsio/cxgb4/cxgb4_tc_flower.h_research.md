# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.h

## Purpose
This header defines the TC flower offload data structures and public helpers used by cxgb4 classifier code. It also captures the pedit field mapping constants needed to translate TC mangle operations into Chelsio filter specification fields.

## Important APIs/Data Structures
- `struct ch_tc_flower_stats` stores previous, current, byte, and last-used counter state.
- `struct ch_tc_flower_entry` combines a `ch_filter_specification`, stats, TC cookie, rhashtable node, RCU callback storage, stats lock, and filter id.
- The pedit field enum and `struct ch_tc_pedit_fields` describe logical editable fields and offsets into `ch_filter_specification`.
- `PEDIT_*` constants define TC pedit offsets for Ethernet, IPv4, IPv6, TCP, and UDP fields.
- `enum cxgb4_action_natmode_flags` and `struct cxgb4_natmode_config` model supported NAT rewrite combinations.
- Public prototypes expose action validation/processing, flower replace/destroy/stats, raw flow rule replace/destroy, and adapter init/cleanup.

## Control Flow
The header does not execute behavior. It defines the shared state layout consumed by `cxgb4_tc_flower.c` and by other TC modules that reuse flower action validation or raw flow-rule programming helpers.

## Dependencies
It includes `<net/pkt_cls.h>` for TC classifier and flow action types and expects `struct ch_filter_specification`, `struct adapter`, `struct net_device`, and rhashtable/RCU types to be available through included driver/kernel headers.

## Integration Points
`cxgb4_tc_matchall.c` uses the action validation and action processing helpers for ingress matchall filters. TC dispatch code uses replace/destroy/stats prototypes. Any module creating direct flow-rule filters can call `cxgb4_flow_rule_replace()` and `cxgb4_flow_rule_destroy()`.

## Risks
The `PEDIT_FIELDS` macro stores byte offsets into `struct ch_filter_specification`; layout changes in that structure can silently alter pedit behavior if the corresponding field names or sizes change. The fixed pedit offset constants represent only a subset of TC mangle capabilities.

## Test/Build Signals
Build signals include successful compilation of flower and matchall modules that include this header. Runtime signals are correct pedit rewrite placement for MAC/IP/port fields and stable rhashtable lookup/free behavior for `ch_tc_flower_entry`.
