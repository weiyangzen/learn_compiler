# Research: sources/linux/net/sched/sch_qfq.c

## Purpose

`sch_qfq.c` implements Quick Fair Queueing Plus, a classful fair-queueing qdisc with timestamped aggregates, group buckets, and per-aggregate DRR scheduling. It aims to provide efficient weighted fair service with bounded scheduling work.

## Important APIs/Data Structures

- `struct qfq_sched` stores root filters, class hash, virtual time `V`, current in-service aggregate, weight sums, group state bitmaps, group array, and nonfull aggregate list.
- `struct qfq_class` stores class id, stats, estimator, leaf qdisc, active-list node, parent aggregate, and DRR deficit.
- `struct qfq_aggregate` groups classes with the same weight and `lmax`, storing virtual start/finish timestamps, budget, active class list, group pointer, and aggregate membership counts.
- `struct qfq_group` stores rounded group timestamps, slot shift/index, front slot, full-slot bitmap, and aggregate slot lists.
- Class operations support change/delete/find, filters, grafting, qlen notify, dump/stats, and walking.

## Control Flow

Initialization creates a filter block and class hash, computes the maximum aggregate class count from device TX queue length, derives slot shifts, initializes all groups and slots, and initializes the nonfull aggregate list.

Class creation parses weight and `lmax`, validates total weight bounds, creates a leaf `pfifo`, optional rate estimator, finds or creates a compatible aggregate, inserts the class in the class hash, and adds it to the aggregate. Existing class changes may move a class between aggregates.

Enqueue classifies by skb priority or filters, increases aggregate `lmax` if a packet exceeds the current bound, enqueues to the class leaf qdisc, updates class/root stats, activates the class within the aggregate, and schedules the aggregate if it was inactive.

Dequeue serves the in-service aggregate. If the aggregate has no active class or insufficient budget, it charges actual service, requeues or deschedules the aggregate, chooses the next eligible aggregate from group bitmaps/slots, then dequeues from the head class using DRR. It updates root backlog/stats, aggregate budget, and virtual time.

## Dependencies

- Qdisc class hash, child qdiscs, TC filters/actions, rate estimators, bit operations, hlist/list APIs, and qdisc stats.
- Netlink options `TCA_QFQ_WEIGHT` and `TCA_QFQ_LMAX`.
- Fixed-point arithmetic constants and packet length helpers.

## Integration Points

- Registers qdisc id `qfq`.
- Root filter block classifies packets into QFQ classes.
- Per-class leaf qdiscs can be grafted and are notified through `qfq_qlen_notify()` when they become empty.
- Class stats expose configured weight and `lmax` as `tc_qfq_stats`.

## Risks

- Aggregate/group timestamp code is intricate; incorrect bitmap or slot movement can break fairness or return no eligible aggregate despite backlog.
- Total weight is capped by `QFQ_MAX_WSUM`; class changes must preserve this invariant.
- Packet sizes larger than `lmax` trigger aggregate migration during enqueue, which can fail and drop.
- Active class list and aggregate active slots must be kept synchronized with child qdisc qlen.
- The listed snapshot contains duplicated comments and duplicated `sch->q.qlen++` in an error branch; these are review/build-quality signals for this corpus copy.

## Test/Build Signals

- Build should compile the fixed-point and bit operations without overflow warnings.
- Functional tests should create multiple classes with different weights and verify relative service over sustained traffic.
- Class change tests should alter weight and `lmax`, including packets larger than configured `lmax`.
- Deletion should reject classes still in use and clean aggregates when the last class is removed.
