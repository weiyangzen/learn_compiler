# Research: sources/linux/net/sched/sch_dualpi2.c

## Purpose

`sch_dualpi2.c` implements the DualPI2 qdisc for L4S and classic traffic. It maintains a classic queue and an internal low-latency L queue, applies PI2 probability updates, uses different marking/drop behavior for classic and scalable traffic, provides step AQM for the L queue, and protects classic traffic from starvation with weighted credit scheduling.

## Important APIs/Data Structures

- `struct dualpi2_sched_data` stores the internal L queue, classic qdisc pointer, classifier block, PI2 target/timer/probability/gains, step-AQM parameters, classic-protection weights/credit, memory and queue limits, ECN classification mask, drop policy flags, split-GSO flag, timestamps, and stats.
- `struct dualpi2_skb_cb` stores enqueue timestamp, step applicability, classification result, and ECT codepoint in qdisc skb private data.
- `dualpi2_skb_classify()` classifies packets by ECN mask, `skb->priority`, or TC filters.
- `dualpi2_qdisc_enqueue()` optionally splits GSO packets and delegates each skb to `dualpi2_enqueue_skb()`.
- `dualpi2_qdisc_dequeue()` selects from C/L queues, applies deferred PI2/step drops if configured, and returns the next packet.
- `dualpi2_timer()` periodically recalculates `pi2_prob` with `calculate_probability()`.
- `dualpi2_change()` parses `TCA_DUALPI2_*` attributes and trims queues to new packet or memory limits.
- `dualpi2_class_ops` provides minimal two-class walking and classifier block access.

## Control Flow

Initialization sets `TCQ_F_DEQUEUE_DROPS`, creates a `pfifo` child qdisc for the L queue, obtains a classifier block, installs default parameters, applies optional netlink config, and starts the PI2 hrtimer. Defaults include a 10,000 packet limit, 15 ms target, 16 ms update interval, alpha/beta gains, 1 ms step threshold, 10/90 classic/L weight split, L4S ECT mask, overload drops, dequeue-time drops, and GSO splitting.

Enqueue first reads ECN bits from IPv4/IPv6 headers and classifies the skb. If split-GSO is enabled, each segment inherits classification and ECT state and is enqueued independently with tree backlog compensation. `dualpi2_enqueue_skb()` enforces packet and memory limits, optionally performs early PI2 marking/drop, timestamps the skb, updates memory/max stats, and enqueues to either the internal L queue or the classic queue. L-queue packets are counted in both the parent qdisc and the child L queue so global scheduling sees the combined backlog.

Dequeue repeatedly calls `dequeue_packet()`, which chooses L or C based on queue availability and the sign of classic-protection credit. L dequeues decrement both L queue and parent accounting; C dequeues use the parent FIFO. If drop-early is disabled, PI2 marking/drop is applied after dequeue. L-queue packets also pass `do_step_aqm()`, which marks ECT packets or drops non-ECT packets when the step threshold applies. Deferred dequeue drops are propagated upward once the loop finishes.

The PI2 timer locks the qdisc root and updates `pi2_prob` from the maximum of classic and L queue head delays, using alpha/beta proportional-integral terms. Change operations update parameters under the tree lock and trim packets until both qlen and memory limits are satisfied.

## Dependencies

The file depends on hrtimers, qdisc core and pfifo child qdisc support, TC classifier blocks/actions, ECN helpers, IPv4/IPv6 header writeability helpers, GSO segmentation, netlink validation policies, random number generation, and `tc_dualpi2_xstats`/`TCA_DUALPI2_*` UAPI definitions.

## Integration Points

- Userspace configures DualPI2 through `tc qdisc ... dualpi2` and `TCA_DUALPI2_*` attributes.
- TC filters can classify packets into classic, L4S, or low-loss/low-latency treatment through classids.
- ECN classification integrates directly with IP ECN bits and optional `ecn_mask`.
- The internal L queue is a child `pfifo` qdisc used privately for low-latency traffic.
- Parent qdisc accounting integrates with `qdisc_tree_reduce_backlog()` for deferred dequeue drops and GSO compensation.

## Risks

- The parent qdisc qlen/backlog includes both C and L traffic while the L queue also maintains child stats; every enqueue/dequeue/drop path must update both consistently.
- Timer-based probability updates lock the root qdisc from an hrtimer context; locking changes must avoid races with change/reset/destroy.
- Probability math is fixed-point and depends on bounded alpha/beta ranges; unit conversion changes can destabilize marking behavior.
- Early vs dequeue drop modes have different accounting and latency tradeoffs.
- Step AQM may drop non-ECT packets in the L queue; classification filters that force non-ECT packets into L treatment can therefore produce drops.
- GSO splitting needs exact backlog compensation when some segments enqueue and others drop.

## Test/Build Signals

- Build signal is successful compilation with scheduler, classifier, ECN, and GSO helpers.
- Runtime tests should cover default qdisc creation, every netlink option, invalid simultaneous packet/time step thresholds, queue trimming after lowering limits, early and dequeue drop modes, overload modes, ECN masks, and split-GSO on/off.
- Behavioral signals include PI2 probability changes over time, L/C delay stats, ECN mark counters, step mark counters, memory usage limits, classic-protection credit movement, and no hrtimer activity after destroy.
