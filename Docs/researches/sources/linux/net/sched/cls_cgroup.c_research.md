# Research: sources/linux/net/sched/cls_cgroup.c

## Purpose
`cls_cgroup.c` implements the `cgroup` traffic-control classifier. It classifies packets by the net_cls cgroup class ID associated with the transmitting task or socket, then optionally gates the match through ematches and executes tc actions.

## Important APIs/data structures
The module registers `cls_cgroup_ops` with kind `"cgroup"`. Its operations are `cls_cgroup_init`, `cls_cgroup_change`, `cls_cgroup_classify`, `cls_cgroup_destroy`, `cls_cgroup_get`, `cls_cgroup_delete`, `cls_cgroup_walk`, and `cls_cgroup_dump`.

`struct cls_cgroup_head` is the single RCU-published filter object for the proto. It stores the handle, `struct tcf_exts`, `struct tcf_ematch_tree`, parent proto, and deferred destroy work. The classifier uses `task_get_classid(skb)` from `net/cls_cgroup.h` to obtain the packet class.

## Control flow
`cls_cgroup_init` leaves `tp->root` empty. `cls_cgroup_change` requires options, requires an initial nonzero handle, rejects mismatched handle changes, allocates a replacement head, initializes and validates actions and ematches, then RCU-publishes the new head and queues the old one for deferred destruction.

Classification reads `tp->root`, returns no match when the head or classid is absent, applies ematches, writes `res->classid` from cgroup state with `res->class = 0`, and returns the result of `tcf_exts_exec`. The delete operation is unsupported, so the object is replaced or destroyed through proto lifecycle rather than removed as an individual filter.

## Dependencies
Dependencies include `net/cls_cgroup.h` for class ID lookup, `net/sock.h`, tc action extension validation/execution, ematch validation/matching/dumping, RCU publication, rtnetlink lifecycle, and module registration through `register_tcf_proto_ops`.

## Integration points
The classifier connects cgroup net_cls configuration to classful qdisc selection. Userspace config enters through `TCA_CGROUP_ACT`, `TCA_CGROUP_POLICE`, and `TCA_CGROUP_EMATCHES`; dump paths expose actions, ematches, and action stats. It relies on `cls_api.c` for proto creation, netlink routing, and chain management.

## Risks
There is only one filter head per proto, and `get` always returns `NULL`; callers expecting handle lookup/delete semantics get unsupported behavior. Dump assumes a non-NULL head, so callers must not dump an unconfigured cgroup proto as a concrete filter. Correct classification depends on `task_get_classid` choosing task versus socket context correctly, especially in softirq transmit paths.

## Test/build signals
Build signals include `CONFIG_CGROUP_NET_CLASSID` and tc action/ematch combinations. Runtime signals include configuring a net_cls cgroup classid, adding a cgroup classifier with a handle and actions, sending packets from tasks/sockets in that cgroup, replacing the classifier, dumping it, and confirming individual delete returns `-EOPNOTSUPP`.
