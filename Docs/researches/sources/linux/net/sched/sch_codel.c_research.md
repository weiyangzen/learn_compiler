# Research: sources/linux/net/sched/sch_codel.c

## Purpose

`sch_codel.c` implements the standalone Controlled Delay qdisc. It wraps the generic CoDel algorithm implementation with a simple FIFO queue, netlink configuration, qdisc stats, and scheduler registration.

## Important APIs/Data Structures

- `struct codel_sched_data` contains `codel_params`, `codel_vars`, `codel_stats`, and a `drop_overlimit` counter.
- `codel_qdisc_enqueue()` timestamps packets and appends them to the FIFO while under `sch->limit`, otherwise drops with `QDISC_DROP_OVERLIMIT`.
- `codel_qdisc_dequeue()` calls generic `codel_dequeue()` with callbacks for dequeueing FIFO head packets and dropping selected packets.
- `codel_change()` parses `TCA_CODEL_TARGET`, `LIMIT`, `INTERVAL`, `ECN`, and `CE_THRESHOLD`.
- `codel_dump()` and `codel_dump_stats()` export config and `tc_codel_xstats`.
- `codel_qdisc_ops` registers qdisc id `"codel"`.

## Control Flow

Initialization sets default limit `1000`, initializes CoDel params/vars/stats, records device MTU, applies optional config, sets bypass when limit is nonzero, and marks that dequeue can drop packets. Enqueue stores CoDel enqueue time and inserts at FIFO tail until the packet limit is reached. Dequeue delegates sojourn-time decisions to `codel_dequeue()`, whose callbacks pull the FIFO head and drop packets. After CoDel internal drops, `qdisc_tree_reduce_backlog()` propagates accumulated drop count and length upward, and successful dequeues update byte stats.

Changing parameters happens under the qdisc tree lock. If the new limit is lower than current qlen, packets are dequeued and dropped until the limit is satisfied, with backlog reduction propagated after the trimming loop. Reset clears the FIFO and reinitializes CoDel variables but leaves configured params and stats structure intact.

## Dependencies

The file depends on generic CoDel headers (`net/codel.h`, `net/codel_impl.h`, `net/codel_qdisc.h`), qdisc queue helpers, prefetching skb metadata, netlink parsing, gnet stats copying, and ECN/CE threshold behavior inside the generic CoDel implementation.

## Integration Points

- Userspace configures the qdisc through `TCA_CODEL_*` netlink attributes.
- Generic CoDel integrates through callbacks for packet length, enqueue time, dequeue, and drop.
- Parent qdiscs receive backlog corrections through `qdisc_tree_reduce_backlog()` after CoDel drops or limit trimming.
- The scheduler core calls it through `codel_qdisc_ops`.

## Risks

- Backlog is decremented in the local `dequeue_func()` and later parent backlog is reduced for CoDel drops; double-counting or missed count resets would corrupt hierarchy accounting.
- Time values are converted from microseconds to CoDel's shifted internal units; changes must preserve precision and range expectations.
- Limit changes can drop multiple packets while locked and must keep `dropped_pkts`/`dropped_bytes` accurate.
- `TCQ_F_CAN_BYPASS` depends on limit semantics; limit zero disables bypass.

## Test/Build Signals

- Build signal is successful compilation with generic CoDel support.
- Runtime tests should cover default config, changing target/interval/limit/ECN/CE threshold, overlimit drops, limit reduction trimming, reset, and stats dump.
- Behavioral signals include increasing `drop_overlimit` on limit drops, CoDel `drop_count`/`ldelay`/`dropping` stats under persistent delay, and ECN/CE counters when marking is possible.
