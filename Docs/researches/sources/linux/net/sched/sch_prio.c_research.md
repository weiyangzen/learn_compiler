# Research: sources/linux/net/sched/sch_prio.c

## Purpose

`sch_prio.c` implements the simple classful priority qdisc. It maintains multiple bands, classifies packets into bands by filter result or priority map, and always dequeues from the highest-priority nonempty band.

## Important APIs/Data Structures

- `struct prio_sched_data` stores band count, root filter list/block, priority-to-band map, and child qdisc pointers.
- `prio_classify()` maps skb priority or classifier result to a child band and handles TC action outcomes.
- Core qdisc callbacks include `prio_enqueue()`, `prio_dequeue()`, `prio_peek()`, `prio_tune()`, `prio_init()`, `prio_reset()`, `prio_destroy()`, and `prio_dump()`.
- Class ops support grafting, leaf lookup, walking, filter block access, class binding, dump, and per-band stats.

## Control Flow

Initialization requires options, gets a filter block, and calls `prio_tune()`. Tuning validates band count and the priority map, preallocates any new `pfifo` children before committing, applies hardware offload, updates `bands` and `prio2band` under tree lock, purges removed bands, hashes new children, and drops old children after unlock.

Enqueue classifies the packet, drops or returns action status if a classifier action consumed it, enqueues to the selected child qdisc, and updates root backlog and qlen on success. Dequeue scans bands from low numeric index to high and returns the first child packet found.

Grafting replaces a specific band child, creating a default `pfifo` when userspace passes `NULL`, and sends a hardware graft notification if supported.

## Dependencies

- TC filter block APIs and classifier action return codes.
- Child qdisc creation/replacement and qdisc stats helpers.
- Optional hardware offload through `TC_SETUP_QDISC_PRIO`.
- Traffic-control ABI `struct tc_prio_qopt`.

## Integration Points

- Registers qdisc id `prio`.
- Exposes a root filter block only; per-band filter blocks are not provided.
- Hardware offload receives replace, destroy, stats, and graft commands.
- Each band is a class whose handle minor is `band + 1`.

## Risks

- The priority map must point only to existing bands; invalid maps are rejected before commit.
- Dequeue is strict priority and can starve lower bands under sustained high-band traffic.
- Root backlog accounting depends on child enqueue/dequeue success and must stay synchronized during graft and reset.
- Offload failures from `prio_offload()` are ignored in tune/destroy paths, so software state remains authoritative.

## Test/Build Signals

- Basic tests use `tc qdisc add ... prio bands N priomap ...`, enqueue traffic with different skb priorities, and verify dequeue order.
- Filter action tests should cover `SHOT`, `STOLEN`, `QUEUED`, and classid selection.
- Graft tests should replace a band child and confirm class stats follow the new child.
- Offload-capable devices can validate `TC_SETUP_QDISC_PRIO` replace/stats/graft behavior.
