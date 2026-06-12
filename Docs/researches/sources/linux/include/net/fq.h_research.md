# Research: sources/linux/include/net/fq.h

## Purpose
Defines generic fair-queuing data structures shared by wireless and scheduling implementations that need DRR-style flow isolation.

## Important APIs/Data Structures
`struct fq_flow` is a per-flow queue with owner tin, DRR list node, skb queue, byte backlog, and deficit. `struct fq_tin` groups flows into new/old flow lists and tracks default flow, backlog, collisions, and transmit counters. `struct fq` owns the flow table, bitmap, tin backlog list, lock, limits, memory counters, quantum, and aggregate counters. Callback typedefs abstract dequeue, free, and filter behavior.

## Control Flow
This header only declares the shared state shape. The intended flow is classification into an `fq_flow`, enqueue onto new/old DRR lists, dequeue by tin, and callback-driven freeing/filtering supplied by the embedding implementation.

## Dependencies
Depends on sk_buff queues, spinlocks, and Linux integer/list types.

## Integration Points
`fq_impl.h` embeds static helper implementations directly into includers that provide callbacks. Users integrate by allocating `struct fq`, initializing tins, and supplying packet-specific dequeue/free/filter functions.

## Risks
The fallback `default_flow` handles hash collisions between tins; users must understand that collisions reduce per-flow isolation. All mutation assumes the `fq->lock` discipline used by the implementation helpers.

## Test/Build Signals
Build coverage comes from modules that include `fq_impl.h`. Runtime signals include queue limit enforcement, memory limit enforcement, DRR fairness across flows/tins, collision accounting, and clean reset/free behavior.
