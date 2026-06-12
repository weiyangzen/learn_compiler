# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_tc.c

## Purpose
`otx2_tc.c` implements TC offload for the OcteonTX2 NIC. It translates cls_flower and matchall requests into NPC MCAM rules, multicast/mirror groups, ingress policers, egress rate controls, packet marks, queue mappings, and HTB delegation.

## Important APIs/Data Structures
Key exported entry points are `otx2_setup_tc()`, `otx2_setup_tc_cls_flower()`, `otx2_init_tc()`, `otx2_shutdown_tc()`, and `otx2_tc_apply_ingress_police_rules()`. MCAM operations are exposed through `otx2_add_mcam_flow_entry()` and `otx2_del_mcam_flow_entry()`. The file operates on `struct otx2_tc_flow`, `struct otx2_flow_config`, `struct npc_install_flow_req`, and kernel TC structures such as `flow_cls_offload`, `flow_rule`, `flow_action`, `flow_block_offload`, and `tc_cls_matchall_offload`.

## Control Flow
`otx2_setup_tc()` dispatches `TC_SETUP_BLOCK` to ingress or egress block callbacks and `TC_SETUP_QDISC_HTB` to QoS HTB code. Flower replace calls allocate a flow node, parse match keys in `otx2_tc_prepare_flow()`, parse actions in `otx2_tc_parse_actions()`, allocate or reorder an MCAM entry, send an `npc_install_flow` mailbox request, and store the node in priority order. Destroy finds by cookie, tears down policer or multicast state, deletes the MCAM entry, reorders remaining entries, and frees the flow with RCU. Stats issue `npc_mcam_entry_stats` and report packet deltas to TC.

## Dependencies
The file depends on Linux TC, flow dissector, VLAN, IPv6, rhashtable/list infrastructure, mailbox request/response helpers, CN10K policer helpers, and `qos.h` for HTB. It uses NIC state in `struct otx2_nic`, including flags, queue bitmaps, mailbox, PCI identity, and `flow_cfg`.

## Integration Points
Ingress offload is registered through `flow_block_cb_setup_simple()`. MCAM programming is performed through the AF mailbox, while CN20K-specific entry management is delegated to CN20K helpers. Packet marks are later consumed in RX by `otx2_txrx.c` via `parse->match_id`. HTB requests are routed to `otx2_setup_tc_htb()` in `qos.c`. Representor TC callbacks reuse `otx2_setup_tc_cls_flower()` with representor-specific `flow_cfg` and `pcifunc`.

## Risks
MCAM entry ordering is delicate because older platforms delete and reinstall higher-priority rules to preserve priority. Error unwinds must release policers, multicast groups, and list nodes consistently. Ingress policing is platform-gated, and unsupported dissector keys or action combinations must fail cleanly through extack. The mark-flow refcount logic is sensitive because it controls the global RX mark flag.

## Test/Build Signals
Build signals are successful compilation with TC, flow dissector, and CN10K symbols. Runtime signals include successful `tc filter add/del/show` for flower rules, correct extack messages on unsupported keys/actions, MCAM mailbox success, packet counters increasing through `FLOW_CLS_STATS`, mirroring/multicast group cleanup, and stable behavior when replacing rules with identical cookies.
