# Research: sources/linux/net/sched/act_ct.c

## Purpose
This file implements the `ct` tc action, integrating traffic control with netfilter conntrack, NAT, helper assignment, marks/labels, fragment handling, and flow-table offload.

## Important APIs/Data Structures
- `tcf_ct_act()` is the runtime action.
- `tcf_ct_init()` parses netlink attributes and installs `struct tcf_ct_params`.
- `struct tcf_ct_flow_table` wraps per-net/per-zone `nf_flowtable` instances in an rhashtable.
- `tcf_ct_flow_table_lookup()` and `tcf_ct_flow_table_process_conn()` provide software-to-flowtable fast paths.
- `tcf_ct_fill_params()` builds templates, NAT ranges, marks, labels, zones, and helpers.
- `act_ct_ops` registers kind `"ct"` with stats and offload support.

## Control Flow
Module init creates an ordered workqueue, initializes the zone flow-table rhashtable, registers the action, and increments `tcf_frag_xmit_count`. Action execution can clear existing conntrack, classify packet family, pull to L3, defragment, trim to network length, reuse cached conntrack when compatible, attempt flow-table lookup, otherwise run `nf_conntrack_in()`, apply NAT, optionally assign helpers, set mark/labels on commit, confirm new connections, add eligible flows to the flow table, restore skb layout, and return the configured tc action.

## Dependencies
The file depends heavily on netfilter conntrack, NAT, helpers, labels, zones, accounting, defragmentation, flow tables, rhashtable, workqueues, tc action APIs, and skb/qdisc control blocks.

## Integration Points
It is built by `CONFIG_NET_ACT_CT`, registered as `"ct"`, and used by tc ingress/clsact pipelines. Offload exposes `FLOW_ACTION_CT` and flow-table metadata to drivers.

## Risks
This is concurrency and lifetime sensitive: RCU params, flow-table refs, workqueue cleanup, module refs, skb nfct refs, and post-confirmation UAF avoidance all matter. NAT/helper support depends on optional Kconfig features. Non-ingress bind is rejected.

## Test/Build Signals
Build with conntrack, flow table, and optional NAT/labels/marks. Tests should cover clear, lookup-only, commit, zones, NAT ranges, helpers, fragments, IPv4/IPv6, flow offload promotion/teardown, dump output, and module unload cleanup.
