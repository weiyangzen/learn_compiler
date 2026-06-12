# Research: sources/linux/net/core/flow_offload.c

## Purpose
`flow_offload.c` provides common helper infrastructure for flow rules, action cookies, flow block callbacks, and indirect flow block offload registration. It lets classifiers and drivers exchange dissector-backed match keys and bind or unbind offload callbacks without every driver reimplementing callback lifetime, duplicate detection, and indirect-device replay.

## Important APIs/Data Structures
Allocation APIs include `flow_rule_alloc()` and `offload_action_alloc()`, both allocating flexible action arrays and defaulting each action's `hw_stats` policy to `FLOW_ACTION_HW_STATS_DONT_CARE`. Match accessor APIs include `flow_rule_match_meta()`, `flow_rule_match_basic()`, `flow_rule_match_control()`, `flow_rule_match_eth_addrs()`, VLAN/CVLAN, ARP, IPv4/IPv6, IP, ports, port ranges, TCP, IPsec, ICMP, MPLS, encapsulated keys, conntrack, PPPoE, and L2TPv3 helpers. They all use the `FLOW_DISSECTOR_MATCH` macro to return key and mask pointers from the rule's dissector.

Flow block APIs include `flow_block_cb_alloc()`, `flow_block_cb_free()`, `flow_block_cb_lookup()`, `flow_block_cb_priv()`, `flow_block_cb_incref()`, `flow_block_cb_decref()`, `flow_block_cb_is_busy()`, `flow_block_cb_setup_simple()`, `flow_indr_dev_register()`, `flow_indr_dev_unregister()`, `flow_indr_block_cb_alloc()`, `flow_indr_dev_setup_offload()`, and `flow_indr_dev_exists()`. Important internal lists are `flow_block_indr_list`, `flow_block_indr_dev_list`, and `flow_indir_dev_list`, all protected by `flow_indr_block_lock`.

## Control Flow
Simple block setup dispatches on `FLOW_BLOCK_BIND` and `FLOW_BLOCK_UNBIND`. Bind rejects duplicate callback identity, allocates a `flow_block_cb`, adds it to the block and driver list, and returns success. Unbind locates the callback, removes it from the flow block and driver list, and returns errors for unsupported commands or missing state.

Indirect registration keeps a refcounted list of registered indirect callbacks. A newly registered indirect device callback is added under the mutex, then `existing_qdiscs_register()` replays stored qdisc/device offload contexts to it. Unregistration decrements the refcount, removes the callback when it reaches zero, collects matching indirect flow block callbacks onto a cleanup list, reoffloads actions with `false`, invokes each cleanup callback outside the main list walk, and frees the registration object.

`flow_indr_dev_setup_offload()` records bind/unbind contexts in `flow_indir_dev_list`, invokes every registered indirect callback, and returns either `-EOPNOTSUPP` when no callback populated the callback list or the number of callbacks that accepted the setup.

## Dependencies
This file depends on flow offload definitions, skb flow dissector target helpers, rtnetlink-visible offload objects, qdisc/action offload hooks, `rhashtable` headers, list APIs, mutexes, refcounts, and slab allocation. It relies on external helpers such as `flow_block_cb_add()`, `flow_block_cb_remove()`, and `tcf_action_reoffload_cb()`.

## Integration Points
The match accessors are consumed by drivers and classifiers translating software filter rules into hardware or lower-layer offload programming. Flow block callback helpers integrate qdisc/classifier binding with driver-private callback lists. Indirect flow offload connects devices such as tunnels or representors to qdisc offload contexts that may already exist when a driver registers.

## Risks
The match helpers assume the caller only requests keys present in the rule's dissector; misuse returns pointers based on offsets rather than validating semantic availability. Refcount and list lifetime are central risks in indirect callback registration. The return value in `flow_indr_dev_setup_offload()` depends on `bo->cb_list` population, so callback implementations must splice or add callbacks correctly. Cleanup callbacks run after removal from shared lists and must tolerate partially torn-down driver state.

## Test/Build Signals
Exported symbols provide link-time coverage for drivers and classifiers. Useful validation includes bind/unbind cycles, duplicate bind rejection, indirect registration after qdiscs already exist, indirect unregistration cleanup, and action reoffload toggling. Build coverage should include consumers that request every exported match helper, especially newer keys such as conntrack, PPPoE, and L2TPv3.
