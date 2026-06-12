# Research: sources/linux/net/sched/sch_cake.c

## Purpose

`sch_cake.c` implements CAKE, a combined shaper, Diffserv tin scheduler, flow/host isolation qdisc, ACK filter, and COBALT active queue management algorithm. It also provides `cake_mq`, a multiqueue wrapper that creates CAKE child qdiscs per transmit queue and shares configuration across them.

## Important APIs/Data Structures

- `struct cake_sched_data` is the main qdisc state: classifier block, tin array, active flow indices, shaper timing, watchdog, rate estimator state, memory limits, queue statistics, and multiqueue synchronization fields.
- `struct cake_sched_config` stores user-visible configuration such as base rate, interval/target, overhead/MPU/ATM flags, Diffserv mode, flow mode, NAT mode, ACK filter, split-GSO, fwmark mask, and shared `cake_mq` state.
- `struct cake_tin_data` holds per-tin flow queues, host tables, backlog arrays, flow-set lists, COBALT parameters, shaper timing, tin DRR state, and stats.
- `struct cake_flow` is each per-flow queue with head/tail skb pointers, DRR deficit, COBALT variables, host indexes, flow-set state, and drop counters.
- `cobalt_should_drop()`, `cobalt_queue_full()`, and `cobalt_queue_empty()` implement the combined CoDel/BLUE AQM state machine.
- `cake_enqueue()` and `cake_dequeue()` are the core qdisc callbacks.
- `cake_policy` validates `TCA_CAKE_*` netlink attributes, while `cake_config_change()`, `cake_change()`, `cake_config_dump()`, `cake_dump()`, and `cake_dump_stats()` handle configuration and reporting.
- `cake_class_ops` exposes minimal class/filter/stat support for per-flow visibility and filter attachment; `cake_mq_qdisc_ops` wraps CAKE under multiqueue helper ops.

## Control Flow

`cake_init()` initializes default configuration, qdisc flags, watchdog, classifier block, quantum division table, tin/flow arrays, overflow heap metadata, and derived rates. Optional netlink options are parsed through `cake_change()`.

On enqueue, CAKE classifies the packet by optional TC filters, fwmark, `skb->priority`, Diffserv DSCP, and flow/host hashing. NAT-aware hashing can rewrite flow keys through conntrack when enabled. The packet is optionally split if GSO splitting is configured, timestamped for COBALT, charged with overhead-adjusted length, and appended to the selected flow. ACK filtering may remove a redundant pure TCP ACK from the same flow. The flow is inserted or promoted in the sparse/bulk/decaying flow lists, tin and global stats are updated, autorate ingress may adjust the configured rate, and memory overlimit triggers `cake_drop()` from the longest backlog flow via the overflow heap.

On dequeue, CAKE first checks shared multiqueue rate sharing and global shaper timing. It selects a tin either by DRR when unlimited or by scheduled shaper time when shaped, then chooses a flow from decaying/new/old lists. Flow DRR deficits determine rotation. Packets are pulled through `cake_dequeue_one()`, evaluated by COBALT for ECN marking or drop, and shaped through `cake_advance_shaper()`. Empty flows either decay until COBALT state clears or leave the flowchain.

Configuration flows parse netlink options, update `cake_sched_config`, reset overhead-derived min/max stats when needed, recompute tin rates/quantums and buffer limit in `cake_reconfigure()`, and clear tins that are no longer active for the selected Diffserv mode. `cake_mq_init()` creates per-TXQ CAKE qdiscs with `mq_init_common()` and shares one config object across them.

## Dependencies

The implementation depends on qdisc core helpers, `qdisc_watchdog`, `pkt_cls` filters, `sch_mq` helper APIs, flow dissector hashing, ECN helpers, TCP/IP header parsing, GSO segmentation, optional conntrack for NAT mode, gnet stats, netdevice queue state, and netlink `TCA_CAKE_*` UAPI definitions.

## Integration Points

- Userspace configures CAKE through `tc qdisc ... cake` or `cake_mq` with `TCA_CAKE_*` options.
- Filters attach through `cake_tcf_block()` and can override flow/host ids.
- The qdisc core calls CAKE through `cake_qdisc_ops`; multiqueue devices can use `cake_mq_qdisc_ops` with `mq_*` helpers.
- Conntrack integration is conditional and used only for NAT-aware flow hashing.
- ECN marking integrates with IP header rewriting through `INET_ECN_set_ce()`.
- Watchdog scheduling integrates with the scheduler core to resume dequeue when the global shaper or decay timers become eligible.

## Risks

- Queue accounting is spread across global qdisc state, per-tin state, per-flow state, split-GSO compensation, ACK-filter removal, heap drops, and tree backlog propagation; small mismatches can corrupt stats or scheduling.
- Packet header parsing and ACK filtering must avoid dropping ACKs that carry state such as newer timestamps, SACK information, ECE/CWR changes, data, or control flags.
- NAT mode depends on conntrack availability and only supports the IPv4 tuple path present in this file.
- The overflow heap must stay synchronized with per-flow backlogs; stale heap entries can cause inefficient drops or fallback rebuilds.
- `cake_mq` shares configuration objects across child qdiscs and forbids direct sub-qdisc reconfiguration; changes must respect shared state and per-queue locking.
- Shaper arithmetic uses fixed-point shifts and derived rate values; extreme rates, MTUs, overheads, or buffer limits need overflow-aware handling.

## Test/Build Signals

- Build signals include successful compilation with `CONFIG_NET_SCHED`, optional `CONFIG_NET_CLS`, optional `CONFIG_NF_CONNTRACK`, and access to internal net scheduler helpers imported by the module.
- Runtime smoke tests should cover `cake` add/change/show, `cake_mq` on a multiqueue device, each Diffserv mode, flow modes, fwmark selection, NAT option with and without conntrack support, split-GSO on/off, ACK filter modes, overhead/raw/ATM/PTM/MPU settings, and ingress/autorate options.
- Behavioral signals include bounded backlog under memory limit, packet dequeue after watchdog scheduling, ECN marks/drops in `tc -s qdisc`, per-tin stats, per-flow class stats, and no stale packets after reset/destroy.
