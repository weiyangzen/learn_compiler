# Research: sources/linux/net/sched/sch_sfq.c

## Purpose

`sch_sfq.c` implements the Stochastic Fairness Queueing qdisc. It hashes packets into per-flow slots, serves active flows with round-robin deficit credit, optionally perturbs the hash to reduce long-lived collisions, and can apply RED/ECN behavior per flow.

## Important APIs/Data Structures

- `struct sfq_sched_data` is the qdisc private state: packet limit, hash divisor, max flow/depth limits, perturbation key/timer, classifier block, hash table, slot array, RED parameters/stats, active-flow tail pointer, and depth lists.
- `struct sfq_slot` represents one active or free flow with an skb list, queue depth, hash value, deficit `allot`, backlog, and RED variables.
- `struct sfq_head dep[]` stores indexed linked lists by queue depth; `dep[0]` is the free-slot list.
- `sfq_classify()` maps an skb to a class using `skb->priority`, tc filters, or `skb_get_hash_perturb()`.
- `sfq_enqueue()`, `sfq_dequeue()`, `sfq_drop()`, `sfq_rehash()`, `sfq_change()`, `sfq_init()`, and `sfq_destroy()` form the qdisc lifecycle.
- `sfq_class_ops` exposes filter block access and per-hash-bucket class stats; `sfq_qdisc_ops` registers the `"sfq"` qdisc.

## Control Flow

Initialization creates the filter block, depth-list anchors, default limits, random perturbation key, hash table, and slot pool. Each slot is initialized as an empty skb list and linked into `dep[0]`.

Enqueue first classifies the skb. A new hash bucket consumes a free slot from `dep[0]`; an existing bucket appends to its slot. If RED is configured, per-slot average queue state can mark ECN or trigger congestion drops. If the slot exceeds `maxdepth`, the code either drops the incoming skb or head-drops from the flow and admits the new skb. After insertion, a first packet in a flow links the slot into the circular active list and grants an initial quantum. If total qdisc length exceeds `limit`, `sfq_drop()` removes packets from the deepest flow.

Dequeue walks the circular active list from `tail->next`, replenishing `allot` by `quantum` when a flow has exhausted credit. It removes the head skb from the selected slot, updates stats and depth lists, deletes the hash mapping if the slot becomes empty, or subtracts the packet length from the slot credit otherwise.

Configuration via `sfq_change()` validates legacy and v1 SFQ options, optional RED parameters, perturb period, depth, divisor, flow count, limit, headdrop, and flags. It trims backlog to the new limit, rotates the perturbation timer, and updates the random hash key when perturbation is enabled. Dump and class callbacks report global options plus per-bucket allot/queue stats.

## Dependencies

The file depends on core qdisc infrastructure (`struct Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`), tc classifier blocks (`tcf_block`, `tcf_proto`, `tcf_classify()`), packet scheduler option types (`tc_sfq_qopt`, `tc_sfq_qopt_v1`), RED helpers, ECN marking, skb hash perturbation, kernel timers, random bytes, and kvmalloc-backed allocation.

## Integration Points

`register_qdisc(&sfq_qdisc_ops)` makes the qdisc available as `tc qdisc ... sfq`; `MODULE_ALIAS_NET_SCH("sfq")` supports module autoloading. The filter block allows tc classifiers/actions to override the stochastic hash. The qdisc reports classes as hash buckets and exposes RED/SFQ xstats through netlink dump paths.

## Risks

Hash collisions can still place unrelated flows in one slot until perturbation or rehash changes mappings. `limit`, `maxdepth`, `maxflows`, and `divisor` must stay mutually consistent or drops/free-slot exhaustion become surprising. Perturbation uses a timer and rehashes queued packets without reordering; mistakes there can corrupt slot/depth lists. RED/ECN options add drop/mark paths that must preserve qdisc backlog accounting. `sfq_reset()` drains through `sfq_dequeue()`, so dequeue invariants also affect teardown.

## Test/Build Signals

Build signals are successful compilation with `CONFIG_NET_SCHED`, classifier/action options, and RED helpers available. Runtime signals include `tc qdisc add ... sfq`, option dumps matching configured quantum/limit/divisor/flows/depth, per-bucket stats from class walks, fair round-robin dequeue across flows, expected drops at `limit` or `maxdepth`, and absence of list/hash corruption warnings during perturbation and qdisc reset/destroy.
