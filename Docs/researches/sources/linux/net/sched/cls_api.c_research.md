# Research: sources/linux/net/sched/cls_api.c

## Purpose
`cls_api.c` is the core Linux traffic-control classifier API. It registers classifier kinds, owns `tcf_block` and `tcf_chain` lifetime, dispatches netlink filter and chain commands, runs classifier chains on packets, manages classifier action extensions, and coordinates hardware offload callbacks.

## Important APIs/data structures
Key exported APIs include `register_tcf_proto_ops`, `unregister_tcf_proto_ops`, `tcf_queue_work`, `tcf_block_lookup`, `tcf_chain_get_by_act`, `tcf_chain_put_by_act`, `tcf_get_next_chain`, `tcf_get_next_proto`, `tcf_block_get_ext`, `tcf_block_get`, `tcf_block_put_ext`, `tcf_block_put`, `tcf_classify`, `tcf_exts_init_ex`, `tcf_exts_destroy`, `tcf_exts_validate_ex`, `tcf_exts_validate`, `tcf_exts_change`, `tcf_exts_dump`, `tcf_exts_terse_dump`, `tcf_exts_dump_stats`, `tc_setup_cb_call`, `tc_setup_cb_add`, `tc_setup_cb_replace`, `tc_setup_cb_destroy`, `tc_setup_cb_reoffload`, `tc_cleanup_offload_action`, `tc_setup_offload_action`, `tcf_exts_num_actions`, and qevent helpers.

Important state includes the global `tcf_proto_base` classifier-kind list guarded by `cls_mod_lock`, `tc_filter_wq` for RCU-delayed cleanup, per-net `struct tcf_net` IDR for shared blocks, `struct tcf_exts_miss_cookie_node` and `tcf_exts_miss_cookies_xa` for hardware action-miss resume cookies, `struct tcf_filter_chain_list_item` for chain-0 head callbacks, and local `struct tcf_chain_info` / `struct tcf_dump_args` helpers for chain insertion and dumping.

## Control flow
Classifier modules register `tcf_proto_ops` through `register_tcf_proto_ops`; netlink creation looks up or autoloads the kind, creates a `tcf_proto`, calls the classifier's `init`, inserts it into a priority-ordered chain, then delegates per-filter changes to `ops->change`. Deletion paths either flush a chain, delete a whole proto, or call `ops->delete` for one filter and remove empty protos.

Packet classification enters `tcf_classify`, optionally resolves TC skb-extension chain/action-miss state, then `__tcf_classify` walks protos, filters by skb protocol, calls `tc_classify`, handles reclassify and goto-chain actions, limits loops, and returns a TC action code or `TC_ACT_UNSPEC`.

Block and chain control flows center on reference counts and locks: `tcf_block_get_ext` creates or reuses blocks, registers owners, installs chain-head callbacks, and binds offload callbacks; `__tcf_block_put` unbinds offloads and flushes chains when the last reference drops. Chain netlink commands create explicit chains, install optional templates, flush and remove chains, or dump chain metadata.

## Dependencies
This file depends on rtnetlink, qdisc class operations, `net/pkt_cls.h`, `net/pkt_sched.h`, classifier modules via `struct tcf_proto_ops`, action APIs, flow offload APIs, RCU, IDR, xarray, workqueues, and net namespace pernet storage. Compile-time behavior changes with `CONFIG_NET_CLS_ACT`, `CONFIG_NET_TC_SKB_EXT`, and module loading support.

## Integration points
It is the integration layer between qdiscs/classes and classifier implementations such as `cls_basic`, `cls_bpf`, `cls_cgroup`, and `cls_flow`. It also bridges tc actions to offload drivers through `flow_block_offload`, `flow_action`, and `TC_SETUP_*` callbacks; exposes rtnetlink handlers for `RTM_NEWTFILTER`, `RTM_DELTFILTER`, `RTM_GETTFILTER`, `RTM_NEWCHAIN`, `RTM_DELCHAIN`, and `RTM_GETCHAIN`; and provides qevent block hooks for qdisc event classification.

## Risks
The main risks are lifetime and concurrency errors across RCU, RTNL, block locks, chain locks, module references, and offload callback locks. `tcf_proto_exists_destroying` and destroy signaling protect against recreating a proto still being torn down, but races here can produce stale classification pointers or duplicated priority/protocol entries. Action-miss cookies deliberately revalidate chain, proto, handle, and extension identity before resuming actions; stale cookies drop packets.

Hardware offload consistency is sensitive: skip-sw filters must actually land in hardware, no-offload devices cannot share an already offloaded block, and replace/destroy paths must update `in_hw_count` and block offload counts exactly once. The snapshot also contains a duplicated `request_module(NET_CLS_ALIAS_PREFIX "%s", kind);` call in `tcf_proto_lookup_ops`, which is harmless at runtime in most cases but is a source-quality signal worth checking against upstream.

## Test/build signals
Build signals include compiling with and without `CONFIG_NET_CLS_ACT`, `CONFIG_NET_TC_SKB_EXT`, classifier modules, and hardware offload support. Runtime signals include iproute2 `tc filter add/change/delete/show`, shared block operations through `TCM_IFINDEX_MAGIC_BLOCK`, chain create/delete/dump, goto-chain/reclassify behavior, module autoload of classifier kinds, and qdisc teardown flushing all filters without RCU or refcount warnings. Offload tests should exercise driver bind/unbind, reoffload, skip-sw rejection, and action miss cookie resume.
