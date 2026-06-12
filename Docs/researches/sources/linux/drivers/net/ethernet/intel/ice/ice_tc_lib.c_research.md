# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_tc_lib.c

## Purpose
`ice_tc_lib.c` implements TC flower offload support for the Intel ice driver. It parses kernel `flow_cls_offload` rules, converts supported match keys and actions into ice advanced switch lookup elements, programs/removes hardware rules, manages ADQ/channel filter bookkeeping, handles switchdev representor forwarding, and includes special LLDP pass/drop behavior for VF/PF egress.

## Important APIs/data structures
Primary external APIs are `ice_add_cls_flower()`, `ice_del_cls_flower()`, `ice_replay_tc_fltrs()`, `ice_locate_vsi_using_queue()`, `ice_drop_vf_tx_lldp()`, `ice_pass_vf_tx_lldp()`, and `ice_is_tunnel_supported()`. The central working object is `struct ice_tc_flower_fltr` from `ice_tc_lib.h`, which carries parsed headers, flags, action, cookie, source/destination VSI, switch recipe/rule IDs, and extack state. Hardware programming flows through `struct ice_adv_lkup_elem`, `struct ice_adv_rule_info`, `struct ice_rule_query_data`, `ice_add_adv_rule()`, and `ice_rem_adv_rule_by_id()`.

## Control flow
Add flow starts in `ice_add_cls_flower()`: reject reset/LLDP-agent/disabled offload cases, reject duplicate cookies, allocate a filter in `ice_add_tc_fltr()`, parse match keys with `ice_parse_cls_flower()`, parse actions with `ice_parse_tc_flower_actions()`, and program hardware via `ice_add_switch_fltr()`. The programming branch uses `ice_eswitch_add_tc_fltr()` for switchdev mode and `ice_add_tc_flower_adv_fltr()` otherwise. Both count lookup elements with `ice_tc_count_lkups()`, fill lookup metadata and protocol fields with `ice_tc_fill_rules()`, call `ice_add_adv_rule()`, and cache returned rule identifiers. Delete flow finds the filter by cookie, removes hardware state with `ice_del_tc_fltr()`, updates channel/DMAC counts, unlinks the hlist node, and frees memory. Replay iterates stored filters and re-adds them after reset.

## Dependencies
This file depends on core ice headers (`ice.h`, `ice_fltr.h`, `ice_lib.h`, `ice_protocol_type.h`), Linux TC flower dissector/action APIs, netdevice tunnel helpers (`netif_is_vxlan`, `netif_is_geneve`, `netif_is_gtp`, `netif_is_pfcp`), VLAN/PPPoE/L2TP/GTP/PFCP types, switchdev representor helpers, and hardware switch rule routines.

## Integration points
It integrates with netdev TC setup paths, ADQ/mqprio channel VSIs, eswitch representor forwarding, tunnel offload configuration, VLAN filtering, VF LLDP policy, reset replay, and PF-level filter lists (`pf->tc_flower_fltr_list`). Error reporting is surfaced through `netlink_ext_ack`.

## Risks
Rule count and lookup fill must stay synchronized; mismatches fail with `-EINVAL`. Tunnel handling is selective: encapsulated source L4 ports and some encap address combinations are rejected. VLAN TPID support is limited to recognized TPIDs, CVLAN requires double VLAN mode, and IPv6 all/loopback masks are rejected. LLDP special cases can affect VF transmit policy globally. Replay ignores return values, so post-reset hardware restoration failures may be silent.

## Test/build signals
Build signals include successful compilation against TC flower, tunnel, representor, and advanced switch APIs. Runtime signals include successful `tc filter add/del` offload with extack messages, `dev_dbg` switch rule logs, correct `pf->num_dmac_chnl_fltrs` and `dest_vsi->num_chnl_fltr` accounting, LLDP pass/drop behavior for VF/PF paths, and rule replay after reset without duplicate or missing hardware rules.
