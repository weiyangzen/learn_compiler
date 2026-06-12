# Research: sources/linux/net/sched/cls_basic.c

## Purpose
`cls_basic.c` implements the `basic` traffic-control classifier. It matches packets with the generic ematch engine, optionally assigns a class ID, and executes configured tc actions or police extensions.

## Important APIs/data structures
The module registers `cls_basic_ops` with kind `"basic"`. Its `tcf_proto_ops` methods are `basic_classify`, `basic_init`, `basic_destroy`, `basic_get`, `basic_change`, `basic_delete`, `basic_walk`, `basic_dump`, and `basic_bind_class`.

`struct basic_head` owns the RCU-visible filter list and an IDR for handles. `struct basic_filter` stores the handle, `struct tcf_exts` action/police extensions, `struct tcf_ematch_tree`, `struct tcf_result`, parent `tcf_proto`, list link, per-CPU `tc_basic_pcnt` counters, and `rcu_work` for delayed destruction.

## Control flow
Initialization allocates `basic_head`, initializes the filter list and handle IDR, and publishes it through `tp->root`. Classification walks `head->flist` under RCU, increments per-CPU check counters, evaluates `tcf_em_tree_match`, copies the stored result on a hit, runs `tcf_exts_exec`, and returns the first nonnegative action result.

`basic_change` parses nested options, validates or allocates a handle, creates a replacement `basic_filter`, initializes extensions, allocates per-CPU counters, validates actions and ematches in `basic_set_parms`, then either `list_replace_rcu`s an old filter or appends a new one. Deletes and destroys remove list/IDR entries, unbind class references, and free filters immediately or through `tcf_queue_work` after action net references are accounted for.

## Dependencies
The classifier depends on `net/pkt_cls.h`, `net/act_api.h`, ematch validation/matching/dumping, tc extension validation and execution, IDR handle allocation, per-CPU counters, RCU list operations, rtnetlink lifetime rules, and `tc_wrapper.h` allocation helpers.

## Integration points
`cls_api.c` calls this module through `tcf_proto_ops` for netlink create/change/delete/dump and packet classification. Classful qdiscs integrate through `tcf_bind_filter`, `tcf_unbind_filter`, and `basic_bind_class`. Userspace config is carried in `TCA_BASIC_CLASSID`, `TCA_BASIC_EMATCHES`, `TCA_BASIC_ACT`, and `TCA_BASIC_POLICE`; dumps expose class ID, packet counters, actions, ematches, and action stats.

## Risks
Replacement must preserve handle uniqueness and cleanly unbind the old class result after publishing the new filter. The per-CPU packet counters are best-effort statistics; allocation failure aborts filter creation. Destruction relies on `tcf_exts_get_net` and queued RCU work to avoid freeing action state while references are still possible.

## Test/build signals
Build coverage needs `CONFIG_NET_CLS_BASIC`, ematch support combinations, and action support combinations. Runtime signals include `tc filter add ... basic match ... action ...`, replacing an existing handle, deleting a filter and observing last-filter proto removal, dumping `TCA_BASIC_PCNT`, and confirming class binding updates after class ID changes.
