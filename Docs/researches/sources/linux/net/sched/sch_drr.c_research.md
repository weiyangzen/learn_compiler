# Research: sources/linux/net/sched/sch_drr.c

## Purpose

`sch_drr.c` implements a classful Deficit Round Robin scheduler. Packets are classified into configured classes, each class has a child qdisc and quantum, and dequeue rotates active classes according to per-class deficit accounting.

## Important APIs/Data Structures

- `struct drr_class` stores class id, basic/queue stats, optional rate estimator, active-list node, child qdisc, quantum, and current deficit.
- `struct drr_sched` stores the active class list, classifier filter list/block, and class hash.
- `drr_change_class()` creates or updates classes and parses optional `TCA_DRR_QUANTUM`.
- `drr_classify()` maps packets using `skb->priority` or attached TC filters.
- `drr_enqueue()` classifies and enqueues into a class child qdisc, activating the class if needed.
- `drr_dequeue()` performs the deficit round-robin loop.
- `drr_class_ops` exposes class create/delete/find/filter/graft/leaf/stats/walk behavior.

## Control Flow

`drr_init_qdisc()` obtains a classifier block, initializes the class hash, and initializes the active list. Classes are created through `drr_change_class()`, which validates quantum, creates a default `pfifo` child qdisc, optionally attaches a rate estimator, inserts the class into the hash, and grows the hash when needed.

Enqueue first tries a priority-derived classid, then TC filters. Classifier actions can steal, queue, trap, shoot, or return a class. A packet without a class is dropped/bypassed. A successfully enqueued packet activates its class by adding it to the active list and initializing deficit to quantum. Parent qlen/backlog are updated after child enqueue success.

Dequeue selects the first active class. If the head packet length fits the class deficit, it dequeues and charges the packet, updates class and qdisc stats, removes the class from active list when the child is empty, and returns the skb. If the packet is too large, it adds another quantum and rotates the class to the tail. Reset clears all child queues and active-list membership; destroy releases filters, children, estimators, and class hash storage.

## Dependencies

The implementation depends on class hash helpers from `sch_api.c`, TC classifier blocks and actions, qdisc child/graft helpers, `pfifo_qdisc_ops`, noop qdisc fallback, gnet stats and rate estimators, and netlink `TCA_DRR_*` attributes.

## Integration Points

- Userspace creates classes and sets quantum through `tc class ... drr`.
- Filters attach at the qdisc root block and bind to classes through class ops.
- Child qdiscs are exposed through `leaf` and can be replaced through `graft`.
- Parent qdisc accounting integrates with child qdisc enqueue/dequeue results.

## Risks

- DRR is unusable without classes; packets that do not classify to a class are dropped by design.
- A child qdisc with a broken `peek` callback triggers `qdisc_warn_nonwc()` and prevents progress for that class.
- Active-list membership must be idempotently removed on child qlen notifications and reset; stale active entries would corrupt rotation.
- Updating class quantum while active changes future service share but does not directly reset deficit.
- Rate estimator and qdisc references must be released on class creation failure and delete/destroy paths.

## Test/Build Signals

- Build signal is successful compilation with classifier and class hash support.
- Runtime tests should create multiple DRR classes with different quantums, attach filters, graft child qdiscs, enqueue traffic to multiple classes, and confirm weighted round-robin service.
- Negative tests should cover missing options, zero quantum, deleting an in-use class, and packets without a matching class.
- Stats signals include class deficit, child qlen/backlog, drops, byte stats, and optional rate estimator dumps.
