# Research: sources/linux/net/sched/sch_multiq.c

## Purpose

`sch_multiq.c` implements the `multiq` qdisc, a classful scheduler that maps packets to child qdiscs based on their selected hardware TX queue and dequeues fairly across available subqueues.

## Important APIs/Data Structures

- `struct multiq_sched_data` stores active bands, maximum bands, current round-robin band, filter list/block, and an array of child qdiscs.
- Classification uses optional TC filters/actions and then `skb_get_queue_mapping()`.
- Core callbacks are `multiq_enqueue()`, `multiq_dequeue()`, `multiq_peek()`, `multiq_tune()`, `multiq_init()`, `multiq_destroy()`, `multiq_graft()`, and class dump/stats/walk helpers.

## Control Flow

Initialization requires options, gets a filter block, sizes `max_bands` from `dev->num_tx_queues`, allocates a qdisc pointer array initialized to `noop_qdisc`, then calls `multiq_tune()`.

Tuning requires a multiqueue device, sets `bands` to `real_num_tx_queues`, removes child qdiscs above the active band count, and creates `pfifo` children for active bands still using `noop_qdisc`.

Enqueue classifies via filters and actions, maps the packet queue mapping to a band, falls back to band 0 for out-of-range mappings, and enqueues to that child. Dequeue rotates `curband`, skips stopped TX queues to avoid head-of-line blocking, and returns the first available child packet.

## Dependencies

- Multiqueue device APIs and TX queue state via `netif_is_multiqueue()`, `netdev_get_tx_queue()`, and `netif_xmit_stopped()`.
- Classifier block APIs through `tcf_block_get()`, `tcf_classify()`, and block binding.
- Child qdisc creation and replacement helpers.

## Integration Points

- Registers qdisc id `multiq`.
- Exposes one class per active hardware TX queue.
- Lets users graft a different qdisc under each band.
- Integrates with TC filters only at the root block; filters can steal/drop/trap packets but do not override the queue mapping in this implementation.

## Risks

- `bands` follows `real_num_tx_queues` while `max_bands` follows `num_tx_queues`; device queue count changes require retuning to avoid stale children.
- The classifier result is not used as a band selector; assuming classid controls the band would be wrong for this file.
- Child qdisc removal above `bands` purges traffic, so changing real TX queue count can drop queued packets.
- `multiq_graft()` assumes class validation has already provided a valid band.

## Test/Build Signals

- Functional tests require a multiqueue device and `tc qdisc add dev DEV root multiq`.
- Stopping an individual TX queue should cause dequeue to skip that band.
- `tc class show` should expose active bands and child handles.
- Retune tests should reduce and restore `real_num_tx_queues` and observe child purge/creation behavior.
