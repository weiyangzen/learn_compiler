# Research: sources/linux/include/net/tc_act/tc_ct.h

## Purpose
Declares private state and inline helpers for the TC conntrack action, including zone, NAT, helper, labels, and flow-table integration metadata.

## Important APIs/data structures
Under `CONFIG_NF_CONNTRACK`, `struct tcf_ct_params` stores helper/template conntrack objects, zone, action fields, mark and label masks, NAT range, action bits, flow-table pointers, and RCU lifetime. `struct tcf_ct` embeds the generic action. Accessors include `tcf_ct_zone()`, `tcf_ct_action()`, `tcf_ct_ft()`, `tcf_ct_helper()`, and `tcf_ct_flow_table_restore_skb()`.

## Control flow
Action execution reads the protected parameter block while holding the action lock, performs conntrack/NAT/flow-table work, and can restore conntrack ownership on skbs from a flow-table cookie. If conntrack or act_ct is disabled, stubs return zero or `NULL`.

## Dependencies
Depends on TC action APIs, `uapi/linux/tc_act/tc_ct.h`, and conditionally netfilter conntrack, NAT, labels, and flowtable structures.

## Integration points
Connects TC ingress/egress pipelines to netfilter conntrack, NAT, helpers, labels, and hardware/software flow-table offload.

## Risks
Conntrack object references must be owned correctly, especially in `tcf_ct_flow_table_restore_skb()`. Protected dereferences assume the TC action lock is held. Stub behavior must keep non-conntrack builds compiling without changing caller semantics.

## Test/build signals
Build signals include `CONFIG_NF_CONNTRACK` and `CONFIG_NET_ACT_CT` combinations. Runtime signals include TC ct commit/lookup/NAT tests, flowtable restoration, helper/label handling, and conntrack reference leak checks.
