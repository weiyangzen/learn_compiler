# Research: sources/linux/net/openvswitch/conntrack.c

## Purpose
This file implements Open vSwitch conntrack action support. It parses CT actions, executes netfilter conntrack lookup/commit/NAT/helper/timeout/label/mark behavior, updates OVS flow keys with connection metadata, serializes CT actions back to netlink, frees CT action templates, and optionally implements per-zone connection limits.

## Important APIs and Data Structures
- `struct ovs_conntrack_info` stores parsed CT action state: helper, zone, template conntrack, commit/force/NAT flags, family, event mask, mark, labels, timeout, and optional NAT range.
- `ovs_ct_execute()` runs lookup or commit for an skb and updates/free behavior on error.
- `ovs_ct_copy_action()` parses a netlink CT action, allocates a conntrack template, attaches helper/timeout information, and appends an `OVS_ACTION_ATTR_CT` action.
- `ovs_ct_fill_key()` and `ovs_ct_put_key()` populate or emit CT fields in flow keys.
- `ovs_ct_clear()` drops skb conntrack association and clears key CT fields.
- Optional conncount support uses `struct ovs_ct_limit_info`, `struct ovs_ct_limit`, `dp_ct_limit_genl_family`, and CT limit commands set/delete/get.

## Control Flow
Action parsing begins in `ovs_ct_copy_action()`: it derives address family from the flow key, initializes a default zone, calls `parse_ct()`, allocates an `nf_conn` template, attaches timeout and helper state, and stores the resulting `ovs_conntrack_info` in the action list.

Execution in `ovs_ct_execute()` temporarily pulls the skb to L3, trims to the configured family, defragments when needed, then either commits or only looks up. Lookup runs `__ovs_ct_lookup()`, which can reuse cached conntrack state, attach the configured template zone, call `nf_conntrack_in()`, perform NAT when appropriate, attach helpers, update action CT extension data, and refresh the OVS key. Commit additionally enforces optional zone limits, applies mark/label/eventmask changes before confirmation, adds act_ct extension data, and calls `nf_conntrack_confirm()`.

The CT limit generic netlink family maintains per-zone limits under `ovs_lock()`, counts existing connections with nf_conncount, and replies with default or per-zone limit/count data.

## Dependencies
The file depends heavily on netfilter conntrack core, labels, helpers, timeouts, zones, seqadj, fragment handling, optional NAT, optional conncount, generic netlink, OVS flow/action netlink helpers, and the OVS namespace object from `datapath.h`.

## Integration Points
`actions.c` calls `ovs_ct_execute()` and `ovs_ct_clear()` from action execution. `flow_netlink` action parsing calls `ovs_ct_copy_action()`, `ovs_ct_action_to_attr()`, `ovs_ct_verify()`, and `ovs_ct_free_action()`. `datapath.c` calls `ovs_ct_init()` and `ovs_ct_exit()` for each network namespace and registers the CT limit family when conncount is enabled.

## Risks
Conntrack execution mutates skb ownership and may return `-EINPROGRESS` when netfilter steals fragments; action execution hides that from userspace. NAT/helper ordering is delicate, especially for unconfirmed connections. Mark and label writes require commit and nonzero masks. Zone limit operations use RCU plus `ovs_lock()` and must not leak replaced limit entries. The code relies on optional config guards; behavior differs substantially without NAT, labels, marks, timeouts, or conncount.

## Test and Build Signals
Build signals require matrices with `CONFIG_NF_CONNTRACK`, `CONFIG_NF_NAT`, `CONFIG_NF_CONNTRACK_LABELS`, `CONFIG_NF_CONNTRACK_MARK`, `CONFIG_NF_CONNTRACK_TIMEOUT`, and `CONFIG_NETFILTER_CONNCOUNT`. Runtime signals include OVS tests for CT lookup, commit, force commit, zones, mark/label writes, helper attachment, timeout policy, NAT source/destination ranges, fragmented packets, CT clear, action dump/restore, and CT limit set/get/delete behavior.
