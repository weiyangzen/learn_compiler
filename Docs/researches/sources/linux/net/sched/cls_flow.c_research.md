# Research: sources/linux/net/sched/cls_flow.c

## Purpose
`cls_flow.c` implements the `flow` traffic-control classifier. It derives a class ID from packet flow keys, skb metadata, socket metadata, route metadata, VLAN tags, rxhash, or conntrack tuples, then optionally hashes or maps that value into a class range and executes tc actions.

## Important APIs/data structures
The module registers `cls_flow_ops` with kind `"flow"`. Its operations are `flow_classify`, `flow_init`, `flow_destroy`, `flow_change`, `flow_delete`, `flow_get`, `flow_dump`, and `flow_walk`.

`struct flow_head` owns the RCU-visible filter list. `struct flow_filter` stores actions, ematches, parent proto, perturbation timer, handle, selected key mask/count, mode, mask/xor/rshift/addend/divisor/baseclass mapping parameters, hash seed, and deferred cleanup work. Helper accessors include `flow_get_src`, `flow_get_dst`, `flow_get_proto`, port getters, interface/priority/mark getters, conntrack-derived getters, route classid, socket UID/GID, VLAN tag, and rxhash.

## Control flow
Classification walks filters under RCU, first applying ematches. If selected keys require packet dissection, it fills `struct flow_keys` with `skb_flow_dissect_flow_keys`, extracts selected key values, and either hashes them with `jhash2` using the filter's random seed or maps the first key through mask/xor/shift/addend. Optional divisor constrains the result, and the final classid is built from `baseclass` plus the computed class offset before `tcf_exts_exec` runs actions.

`flow_change` parses options, validates key masks, mode, base class, namespace restrictions for socket UID/GID keys, and perturbation settings. New filters require an explicit handle and key set; replacements copy old parameters then override supplied attributes. Hash perturbation uses a deferrable timer to periodically refresh `hashrnd`. Delete and destroy remove filters from the RCU list and free timers, ematches, and actions after the RCU/action lifetime rules are satisfied.

## Dependencies
The classifier depends on flow dissector APIs, skb metadata helpers, jhash, random bytes, VLAN helpers, route classid support, socket credential access, optional `CONFIG_NF_CONNTRACK`, tc actions, ematches, timers, RCU lists, and block helpers such as `tcf_block_netif_keep_dst`.

## Integration points
It plugs into `cls_api.c` as a classifier kind and uses standard `TCA_FLOW_*` netlink attributes for keys, mode, baseclass, arithmetic transforms, divisor, actions, police, ematches, and perturbation. It integrates with classful qdiscs by producing `res->classid`; shared blocks require explicit `baseclass` because there is no unique owning qdisc handle.

## Risks
Key validation is important: non-hash mode cannot accept multiple keys, socket UID/GID keys are restricted to the initial user namespace, and shared blocks must provide a base class. Hash perturbation changes class distribution over time, which is intended for load spreading but can surprise users expecting stable classification. Conntrack-dependent keys fall back to regular flow keys when conntrack is unavailable.

This repository snapshot also shows a duplicated `case FLOW_KEY_NFCT:` label in `flow_key_get`, which would be a compile error in normal C. Treat that as a source/build risk to verify before relying on this file.

## Test/build signals
Build signals include configurations with and without `CONFIG_NF_CONNTRACK`, `CONFIG_IP_ROUTE_CLASSID`, and ematch/action support. Runtime signals include adding map and hash mode filters, multiple-key hash classification, perturbation timer behavior, shared-block baseclass validation, socket UID/GID rejection outside `init_user_ns`, dumps of all `TCA_FLOW_*` parameters, and delete/destroy paths with timer shutdown.
