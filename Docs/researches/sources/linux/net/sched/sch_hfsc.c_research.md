# Research: sources/linux/net/sched/sch_hfsc.c

## Purpose
`sch_hfsc.c` implements the Hierarchical Fair Service Curve scheduler. HFSC provides hierarchical link sharing, real-time service, and optional upper-limit service using service curves attached to classes.

## Important APIs/Data Structures
`struct hfsc_sched` is qdisc private state. It contains the default class id, root class, class hash, global eligible RB tree, and watchdog.

`struct hfsc_class` stores class metadata, stats, filter block, hierarchy links, leaf child qdisc, active-tree nodes, service accounting, runtime scheduling timestamps, internal service curves for real-time/fair-share/upper-limit, runtime curves, flags, and active-period counters.

`struct internal_sc` is the scaled internal representation of a two-segment service curve. `struct runtime_sc` represents a service curve shifted to a runtime origin. Helper functions convert netlink `tc_service_curve` values, compute x/y projections, and update runtime curves.

Class ops are provided by `hfsc_class_ops`; qdisc ops are `hfsc_qdisc_ops`.

## Control Flow
Qdisc initialization requires `tc_hfsc_qopt`, sets the default class, initializes the class hash and watchdog, obtains the root filter block, creates a default `pfifo` root leaf qdisc, and inserts the root class.

Class changes parse optional real-time (`RSC`), fair-share (`FSC`), and upper-limit (`USC`) service curves. Existing classes update runtime curves and, if backlogged, refresh eligible/deadline and virtual-time state. New classes require at least real-time or fair-share service, attach under the requested parent, create a default leaf qdisc, insert into the class hash and sibling list, and adjust hierarchy levels.

Enqueue classifies to a leaf using skb priority, root and inner filter chains, or default class. It enqueues to the leaf qdisc, increments parent qdisc backlog/qlen, and when a class becomes newly backlogged initializes real-time eligible/deadline state and fair-share virtual-time state.

Dequeue first tries real-time scheduling by finding the eligible class with the minimum deadline. If none is currently eligible, it selects the fair-share leaf with minimum virtual time that fits upper-limit constraints. If no class fits, it schedules the watchdog for the next eligible/fit time. Successful dequeue updates class byte stats, virtual-time state, real-time cumulative work, eligible/deadline state, and parent qdisc backlog.

## Dependencies
The file depends on qdisc/classful APIs, classifier APIs, service curve netlink structures, RB-tree helpers, qdisc watchdogs, psched time, gen estimators, and `pfifo_qdisc_ops`/`noop_qdisc` for leaf queues.

## Integration Points
The qdisc registers as `hfsc` and module alias `net-sch-hfsc`. `tc` can add/change/delete/graft classes, attach filters at root or inner classes, dump service curves, and inspect class stats.

HFSC integrates tightly with child qdiscs: leaf qdiscs may be grafted, qlen notifications remove classes from active trees, and non-work-conserving children are detected by peek/dequeue consistency checks.

## Risks
HFSC scheduling state is mathematically dense. Incorrect service-curve scaling, runtime curve updates, or RB-tree ordering can break real-time guarantees or link sharing. The code has multiple active trees (`eligible`, per-class `vt_tree`, per-class `cf_tree`) that must be updated together when classes become active/passive.

Class hierarchy changes can force an `rt` parent to `sc` by upgrading real-time to fair-share, which is reported via extack. Dequeue can return NULL even with queued packets when upper-limit constraints prevent service; watchdog scheduling must then be correct to avoid stalls.

## Test/Build Signals
Build signals include successful registration of classful qdisc ops and service-curve conversion helpers. Runtime signals include `tc qdisc add ... hfsc`, class add/change/delete/graft flows, filter classification down the hierarchy, default class fallback, real-time deadline ordering, fair-share virtual-time ordering, upper-limit throttling with watchdog wakeups, qlen notifications from child qdiscs, and consistent `tc -s class` stats for level, period, work, and rtwork.
