# Research: sources/linux/net/sched/sch_api.c

## Purpose

`sch_api.c` is the traffic-control packet scheduler control plane. It registers qdisc implementations, resolves qdisc handles and class handles, creates/changes/grafts/deletes qdiscs from rtnetlink requests, dumps qdisc and class state, manages common rate/size tables, provides qdisc watchdog timers, and exposes shared helpers used by individual scheduler modules.

## Important APIs/Data Structures

- `register_qdisc()` and `unregister_qdisc()` maintain the global `qdisc_base` list under `qdisc_mod_lock`, validate required `Qdisc_ops` callbacks, fill noop defaults, and hold/release module ownership through the lookup paths.
- `qdisc_lookup()`, `qdisc_lookup_rcu()`, `qdisc_hash_add()`, and `qdisc_hash_del()` map traffic-control handles to qdiscs attached to root, ingress, or hashed child positions.
- `qdisc_get_rtab()`, `qdisc_put_rtab()`, `qdisc_get_stab()`, `qdisc_put_stab()`, and `__qdisc_calculate_pkt_len()` implement shared rate tables and size tables used by shaping qdiscs.
- `qdisc_watchdog_init*()`, `qdisc_watchdog_schedule_range_ns()`, and `qdisc_watchdog_cancel()` provide timer scheduling for qdiscs that defer dequeue until a future transmit time.
- `qdisc_class_hash_*()` implements reusable class hash-table management for classful qdiscs.
- `qdisc_tree_reduce_backlog()` propagates drops/backlog reductions up a qdisc hierarchy and invokes optional class `qlen_notify` callbacks.
- `qdisc_offload_dump_helper()`, `qdisc_offload_graft_helper()`, and `qdisc_offload_query_caps()` mediate hardware offload interaction through `ndo_setup_tc`.
- `rtm_tca_policy` defines common `TCA_*` netlink attribute validation for qdisc and class requests.

## Control Flow

`pktsched_init()` registers per-netns `/proc/net/psched` support, built-in qdiscs, rtnetlink handlers for qdisc/class messages, and TC wrapper state. Qdisc modules later call `register_qdisc()` so `tc_modify_qdisc()` can resolve `TCA_KIND`, optionally request a module, and enter `__tc_modify_qdisc()`.

Creation flows parse `tcmsg` and `TCA_*` attributes, locate a parent qdisc/class or root/ingress queue, call `qdisc_create()` for allocation and qdisc-specific `ops->init()`, then call `qdisc_graft()` to attach the new qdisc. Existing qdisc changes call `qdisc_change()`, which delegates option parsing to `ops->change()` and replaces common STAB/rate-estimator state.

Delete/get flows enter `tc_get_qdisc()` and `__tc_get_qdisc()`, resolve the target by parent/classid or handle, verify kind/handle consistency, and either graft `NULL` to delete or emit a `RTM_NEWQDISC` notification. Dump flows iterate devices, root qdiscs, ingress qdiscs, and the qdisc hash with resumable `cb->args` cursors.

Traffic-class flows in `tc_ctl_tclass()` resolve the owning classful qdisc, validate class ids, call class ops (`change`, `delete`, `find`, `walk`, `dump`, `dump_stats`), and rebind filters when class identity changes. `tc_dump_tclass()` uses qdisc class walkers to stream class dumps.

## Dependencies

This file depends on core kernel and networking infrastructure: net devices and queues, rtnetlink/netlink parsing, qdisc allocation/destruction from `sch_generic`, classifier APIs from `pkt_cls`, gnet stats, BPF module references, hrtimers, procfs, per-netns operations, TC wrapper initialization, and tracepoints. It also references built-in qdisc ops such as `pfifo_fast_ops`, `pfifo_qdisc_ops`, `bfifo_qdisc_ops`, `pfifo_head_drop_qdisc_ops`, `mq_qdisc_ops`, `noqueue_qdisc_ops`, `noop_qdisc_ops`, and `noqueue_qdisc_ops`.

## Integration Points

- Individual qdisc modules integrate by providing `struct Qdisc_ops` and optional `struct Qdisc_class_ops`.
- Userspace `tc` integrates through `RTM_NEWQDISC`, `RTM_DELQDISC`, `RTM_GETQDISC`, `RTM_NEWTCLASS`, `RTM_DELTCLASS`, and `RTM_GETTCLASS` rtnetlink messages.
- Drivers integrate hardware offload through `dev->netdev_ops->ndo_setup_tc`.
- Classifiers integrate through `tcf_block`, class binding, and class walkers.
- Per-device queue attachment integrates with `dev_graft_qdisc()`, `dev_activate()`, `dev_deactivate()`, root qdisc pointers, ingress queue qdisc pointers, and multiqueue attach operations.

## Risks

- Qdisc grafting has complex lifetime and refcount rules, especially for ingress/clsact qdiscs and filter requests; ordering mistakes can expose stale miniqdisc pointers or destroy qdiscs still referenced by filters.
- Backlog and qlen accounting must remain consistent across child qdiscs, parent qdiscs, drop paths, and offload paths; mismatches affect scheduling and stats.
- Netlink flag handling has legacy behavior for create/change/replace/exclusive requests; changing it can break existing `tc` workflows.
- Shared STAB/rate table refcounts and RCU freeing must be balanced on every error path.
- Locking spans RTNL, per-device ops locks, qdisc tree locks, RCU, module locks, and hrtimer callbacks; new code must preserve those boundaries.
- Hardware offload errors are sometimes advisory and sometimes fatal depending on graft context, so reporting behavior should not be simplified without checking caller expectations.

## Test/Build Signals

- Build coverage requires compiling packet scheduler core with representative qdisc modules and `CONFIG_NET_SCHED`.
- Runtime smoke tests should cover `tc qdisc add/change/replace/del/show`, root and class grafts, ingress/clsact creation, class create/delete/show, invisible qdisc dumps, STAB/rate-estimator attributes, and module autoload through `TCA_KIND`.
- Accounting signals are stable `tc -s qdisc`/`tc -s class` qlen, backlog, drop, and xstats after enqueue/dequeue/drop operations.
- Offload signals include expected `TCA_HW_OFFLOAD` dumps and driver `ndo_setup_tc` success/failure behavior.
- Timer users should verify that qdiscs using `qdisc_watchdog` reschedule dequeue and cancel timers on reset/destroy.
