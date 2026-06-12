# Research: sources/linux/include/net/pkt_cls.h

## Purpose
Declares traffic-control classifier blocks/chains/extensions, ematches, action handling, offload command structures, qevents, and TC SKB extension toggles.

## Important APIs/Data Structures
`struct tcf_walker`, `struct tcf_exts`, ematch structs/ops, block and chain accessors, `tcf_classify`, action validation/dump helpers, offload callback APIs, qevent helpers, and many `tc_*_qopt_offload` payloads.

Source inventory: 61 structs, 31 enums, 0 callback typedefs, 12 macros, and 82 function declarations or inline helpers. Representative structs: `tcf_walker`, `tcf_block_ext_info`, `tcf_qevent`, `tcf_block`, `tcf_proto`, `tcf_block_cb`, `tcf_chain`, `netlink_ext_ack`, plus 53 more. Representative enums: `flow_block_binder_type`, `tc_setup_type`, `tc_clsu32_command`, `tc_matchall_command`, `tc_clsbpf_command`, `tc_mq_command`, plus 8 more. Representative macros: `TC_ACT_CONSUMED`, `NET_CLS_ALIAS_PREFIX`, `MODULE_ALIAS_NET_CLS`, `tcf_exts_for_each_action`, `tcf_act_for_each_action`, `MODULE_ALIAS_TCF_EMATCH`, `tcf_em_tree_validate`, `tcf_em_tree_destroy`, `tcf_em_tree_dump`, `tcf_em_tree_match`, plus 2 more. Representative functions/helpers: `register_tcf_proto_ops`, `unregister_tcf_proto_ops`, `tcf_queue_work`, `tcf_chain_get_by_act`, `tcf_chain_put_by_act`, `tcf_get_next_chain`, `tcf_get_next_proto`, `tcf_block_netif_keep_dst`, `tcf_block_get`, `tcf_block_get_ext`, plus 72 more.

## Control Flow
Classifier users acquire blocks/chains, validate extensions/actions from netlink attributes, classify SKBs against proto chains, execute or offload actions, dump state/stats, and notify drivers through TC setup callbacks.

## Dependencies
The header includes `<linux/pkt_cls.h>`, `<linux/workqueue.h>`, `<net/sch_generic.h>`, `<net/act_api.h>`, `<net/net_namespace.h>`. Its include guard is `__NET_PKT_CLS_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#ifdef`, `#if `.

## Integration Points
Shared by qdiscs, classifier modules, action modules, flow offload, driver TC offloads, netlink policy code, and optional classifier/action kernel configs.

## Risks
Many APIs have stub variants under configs. Action ownership, extack reporting, offload flag semantics (`skip_hw`, `skip_sw`, `in_hw`), and RCU work scheduling are subtle compatibility points.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/pkt_cls.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
