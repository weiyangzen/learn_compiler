# Research: sources/linux/block/bfq-wf2q.c

## Purpose
This file implements BFQ's hierarchical B-WF2Q+ scheduling engine. It is responsible for maintaining active and idle service trees, translating weights into virtual time, activating and deactivating entities, updating fairness timestamps, and selecting the next leaf `bfq_queue` to serve.

## Important APIs/Data Structures
- `bfq_entity_to_bfqq()`, `bfq_entity_service_tree()`, and `bfq_entity_of()` are the key conversion helpers between generic scheduler entities and concrete BFQ queues or trees.
- The rbtree manipulation helpers `bfq_insert()`, `bfq_extract()`, `bfq_active_extract()`, `bfq_idle_insert()`, and `bfq_put_idle_entity()` maintain active and idle membership while preserving `min_start`, `first_idle`, `last_idle`, and weight sums.
- `bfq_ioprio_to_weight()` and `__bfq_entity_update_weight_prio()` convert user-visible priorities and pending weight changes into effective scheduler weights.
- `bfq_bfqq_served()` and `bfq_bfqq_charge_time()` advance service and virtual time after dispatch, including the slow-queue "charge time instead of bytes" path.
- The entity state-machine entry points are `bfq_activate_bfqq()`, `bfq_requeue_bfqq()`, `bfq_deactivate_bfqq()`, `bfq_add_bfqq_busy()`, and `bfq_del_bfqq_busy()`.
- Queue selection is centered on `bfq_lookup_next_entity()`, `next_queue_may_preempt()`, `bfq_get_next_queue()`, and `__bfq_bfqd_reset_in_service()`.

## Control Flow
The core flow starts when an inactive queue receives work: `bfq_add_bfqq_busy()` marks it busy, updates group counters, and calls `bfq_activate_bfqq()`, which walks the queue's entity and its ancestors through `bfq_activate_requeue_entity()`. Activation inserts or repositions entities in class-specific active trees and refreshes each level's cached `next_in_service` candidate. When dispatch needs a queue, `bfq_get_next_queue()` walks from the root group's `sched_data` down the hierarchy by repeatedly taking `sd->next_in_service`, setting it in service, and descending through child schedulers until a leaf `bfq_queue` is reached. As service is consumed, `bfq_bfqq_served()` updates per-entity service and advances service-tree virtual time; if a queue consumes budget slowly, `bfq_bfqq_charge_time()` inflates the charged service to approximate time fairness. When a queue becomes idle or expires, `bfq_deactivate_entity()` / `bfq_del_bfqq_busy()` remove or idle-tree it, repair parent state, and recompute `next_in_service`. Finally, `__bfq_bfqd_reset_in_service()` clears the in-service path and drops the service reference when the current queue fully leaves scheduling.

## Dependencies
The file depends directly on `bfq-iosched.h` for all scheduler objects, queue/group conversion, logging, and config-conditional behavior. It uses rbtree primitives, jiffies/time helpers, and 64-bit division for virtual-time math. Group-specific paths depend on `CONFIG_BFQ_GROUP_IOSCHED` and on `struct bfq_group` fields declared in the header.

## Integration Points
This is the algorithmic core used by the rest of BFQ. Request-management code feeds it queue activations, expirations, and service measurements; blk-cgroup integration supplies hierarchical entities and pending-request counts; trace and debugging infrastructure consume the `bfq_log_bfqq()` messages emitted during scheduling updates. Exported functions in this file are the scheduler-facing API declared by `bfq-iosched.h`.

## Risks
Correctness depends on subtle invariants: `next_in_service`, `in_service_entity`, service-tree weight sums, and `min_start` metadata must stay synchronized across active and idle rbtrees. The comments call out a deliberate unfairness tradeoff in `__bfq_entity_update_weight_prio()`, where weight changes can happen earlier than ideal to keep the state machine manageable. Hierarchical service is also sensitive to whether an entity stays on the active tree while in service; the `bfq_no_longer_next_in_service()` logic and the delayed reset in `__bfq_bfqd_reset_in_service()` are easy places for latent bugs.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_BFQ_GROUP_IOSCHED`, because the file provides different parent-budget and active-entity paths under that guard. Runtime signals are BFQ trace messages for finish-time calculation and queue state transitions, stable busy-queue counters from `bfq_tot_busy_queues()`, and absence of queue leaks or starvation when entities move between active, idle, and in-service states.
