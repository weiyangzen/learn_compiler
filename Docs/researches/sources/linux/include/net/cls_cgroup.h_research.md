# Research: sources/linux/include/net/cls_cgroup.h

## Purpose
`cls_cgroup.h` exposes the net_cls cgroup classifier state and helpers for deriving traffic-control class IDs from tasks or sockets.

## Important APIs/data structures
When `CONFIG_CGROUP_NET_CLASSID` is enabled, `struct cgroup_cls_state` embeds `cgroup_subsys_state` and stores a `classid`. Helpers include `task_cls_state`, `task_cls_classid`, `sock_update_classid`, `__task_get_classid`, and `task_get_classid`.

## Control flow
Normal task context reads the current task's classid under RCU. `sock_update_classid` snapshots that value into socket cgroup data. In softirq context, `task_get_classid` avoids trusting `current` and falls back to the skb's full socket classid when available.

## Dependencies
The header depends on cgroup CSS lookup, RCU, interrupt/softirq state, `sock_cgroup_data`, `skb_to_full_sk`, and inet socket declarations.

## Integration points
It integrates traffic-control classifiers with cgroup net_cls configuration and socket metadata used during transmit classification.

## Risks
Context handling is the main risk: reading `current` in softirq would misclassify packets, so the softirq fallback must remain correct. When the config is disabled, helpers compile to no-op/zero behavior.

## Test/build signals
Build coverage depends on `CONFIG_CGROUP_NET_CLASSID`. Useful signals include cls_cgroup qdisc/classifier tests, socket transmission from task and softirq paths, and ensuring disabled-config users compile against the stubs.
