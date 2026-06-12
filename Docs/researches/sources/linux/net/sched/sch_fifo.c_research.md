# Research: sources/linux/net/sched/sch_fifo.c

## Purpose
`sch_fifo.c` implements simple FIFO qdiscs: packet-limited `pfifo`, byte-limited `bfifo`, and `pfifo_head_drop`. It also provides exported helpers for classful qdiscs that need default FIFO child queues.

## Important APIs/Data Structures
The file defines three `Qdisc_ops` objects: `pfifo_qdisc_ops`, `bfifo_qdisc_ops`, and `pfifo_head_drop_qdisc_ops`. The regular FIFO variants export their ops symbols for use by other schedulers.

No private qdisc data is used; limits live in `sch->limit`. `struct tc_fifo_qopt` is the netlink option payload for setting or dumping the limit.

`fifo_set_limit()` and `fifo_create_dflt()` are exported helper APIs. `fifo_set_limit()` synthesizes a `tc_fifo_qopt` netlink attribute and calls a FIFO qdisc's `.change`; `fifo_create_dflt()` creates a default child qdisc and applies a limit.

## Control Flow
`pfifo_enqueue()` admits packets while `q.qlen < limit`; `bfifo_enqueue()` admits packets while `qstats.backlog + packet_len <= limit`. Both append to the tail through `qdisc_enqueue_tail()` and drop over limit.

`pfifo_tail_enqueue()` implements head drop for a full packet FIFO: if limit is zero it drops the incoming packet; if full it removes the head skb, counts the drop, enqueues the new skb at tail, and adjusts parent backlog with `qdisc_tree_reduce_backlog()`.

`__fifo_init()` parses `struct tc_fifo_qopt` or defaults to `tx_queue_len`, multiplied by MTU for `bfifo`. It toggles `TCQ_F_CAN_BYPASS` when the limit can accept at least one packet or one MTU-sized byte packet. Regular FIFO init/dump paths also notify hardware offload.

## Dependencies
The file depends on core qdisc queue helpers from `net/pkt_sched.h`, classifier definitions for exported qdisc use, netlink attribute helpers, and device MTU/tx queue length from `qdisc_dev()`.

Hardware offload paths use `tc_fifo_qopt_offload`, `TC_SETUP_QDISC_FIFO`, `tc_can_offload()`, `ndo_setup_tc`, and `qdisc_offload_dump_helper()`.

## Integration Points
`pfifo` and `bfifo` are default child qdiscs for many classful schedulers. `fifo_create_dflt()` is directly useful to schedulers that need a child queue with a configured limit.

Hardware drivers can receive FIFO replace, destroy, and stats commands. The qdisc dump path reports the current limit through `TCA_OPTIONS`.

## Risks
`fifo_set_limit()` identifies FIFO qdiscs by checking `q->ops->id + 1` against `"fifo"`, which is intentionally described as a hack; new FIFO-like ids can accidentally match or fail to match.

Head-drop accounting is more complex than normal tail-drop: it drops an old packet but returns congestion notification for the newly enqueued packet and adjusts tree backlog only for the removed bytes. Offload state can diverge if driver callbacks fail silently because init/destroy helpers do not propagate errors.

## Test/Build Signals
Build signals are successful compilation of the exported `pfifo_qdisc_ops`, `bfifo_qdisc_ops`, `fifo_set_limit`, and `fifo_create_dflt`. Runtime signals include `tc qdisc add ... pfifo limit N`, `bfifo limit BYTES`, `pfifo_head_drop`, qlen/backlog limit enforcement, `TCQ_F_CAN_BYPASS` behavior for nonzero limits, and FIFO offload callback coverage on capable devices.
