# Research: sources/linux/net/sched/sch_netem.c

## Purpose

`sch_netem.c` implements the network emulator qdisc. It can delay, jitter, drop, ECN-mark, duplicate, reorder, corrupt, rate-limit, and slot packets using random and correlated models, with an optional child qdisc for classful staging.

## Important APIs/Data Structures

- `struct netem_sched_data` stores the time-ordered queues, optional child qdisc, watchdog, delay/loss/dup/reorder/corrupt/rate/slot settings, PRNG state, correlation states, distribution tables, and loss-model state.
- `struct disttable` stores variable-length signed distribution samples.
- `struct netem_skb_cb` stores each delayed packet's `time_to_send` in qdisc private skb control data.
- Key paths are `netem_enqueue()`, `netem_dequeue()`, `netem_change()`, `netem_dump()`, `tfifo_enqueue()`, `tfifo_reset()`, loss-model helpers, and slot/rate helpers.

## Control Flow

Initialization seeds the PRNG, initializes the watchdog, sets the random loss model, and applies userspace options through `netem_change()`.

Enqueue decides duplicate count, loss/ECN marking, optional orphaning for delayed packets, packet cloning for duplication, corruption with GSO segmentation if needed, queue-limit handling, reinsertion of duplicates at the root qdisc, and calculation of send time from latency, jitter distribution, rate serialization, and reordering gap state. Delayed packets go into a hybrid time FIFO: a linear tail path for monotonic times and an rbtree for out-of-order times.

Dequeue first drains immediate reorder-head packets, then looks at the earliest delayed skb from the rbtree or linear queue. If its send time and slot constraints have passed, it removes it, optionally enqueues it into the child qdisc, and then continues. Otherwise it may dequeue from the child or arm the watchdog for the next send/slot time.

Configuration parses the legacy `tc_netem_qopt` plus appended netlink attributes for distributions, correlated loss models, ECN, 64-bit rate/delay/jitter, slots, and PRNG seed. It validates negative time and slot values, prevents unsafe mixes of duplicating netems in a qdisc tree, swaps distribution tables under the qdisc lock, and frees old tables after unlock.

## Dependencies

- Qdisc watchdog, netlink parsing, skb GSO segmentation, checksum helpers, rbtree helpers, PRNG/random APIs, reciprocal division, and rtnl skb freeing.
- ECN helper `INET_ECN_set_ce()`.
- Optional child qdisc class ops for grafting one child.
- Time conversion through `PSCHED_TICKS2NS()` and nanosecond `ktime_get_ns()`.

## Integration Points

- Registers qdisc id `netem` and prints `netem: version 1.3` at module init.
- Userspace `tc netem` controls the packed qopt and nested attributes handled by `netem_change()`.
- `check_netem_in_tree()` integrates with qdisc hierarchy scanning to prevent duplicating netem instances from mixing with other netems in the same tree.
- The class ops expose one optional child qdisc as class `1`.

## Risks

- Delayed skb storage reuses skb linkage/rbnode/dev fields; dequeue must restore `skb->dev` and unlink state correctly.
- Duplication reinserts a clone at the root qdisc and temporarily disables duplicate probability to avoid recursive duplication.
- Rate and slot scheduling interact with delay and child qdiscs; incorrect watchdog scheduling can stall packets.
- Distribution tables are dynamically allocated and swapped; error paths must free newly allocated tables without losing old state.
- The listed snapshot contains duplicated `get_slot()` and duplicated `goto deliver;` lines, which are build or review signals for this corpus copy.

## Test/Build Signals

- Build should cover `netem_policy` attribute indexes, distribution allocation, and GSO segmentation helpers.
- Functional tests include fixed delay, jitter distribution, loss/ECN, duplicate, reorder gap, corrupt, rate, and slot configurations with `tc qdisc`.
- Seeded PRNG tests can verify repeatability when `TCA_NETEM_PRNG_SEED` is dumped and restored.
- Tree tests should reject unsafe combinations of duplicating netem with other netem qdiscs.
