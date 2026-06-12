# Research: sources/linux/include/net/fq_impl.h

## Purpose
Provides static fair-queuing implementation helpers intended to be embedded by includers. It implements flow initialization, classification, enqueue/dequeue, dropping, filtering, reset, and allocation around `struct fq`.

## Important APIs/Data Structures
Key helpers include `fq_init()`, `fq_reset()`, `fq_tin_init()`, `fq_tin_enqueue()`, `fq_tin_dequeue()`, `fq_flow_dequeue()`, `fq_flow_drop()`, `fq_flow_filter()`, and `fq_tin_filter()`. It uses `fq_flow`, `fq_tin`, `fq`, callback types from `fq.h`, and a bitmap to track active hashed flows.

## Control Flow
Enqueue hashes an skb with `skb_get_hash()`, scales it to the flow table, classifies it against a tin, accounts packet bytes/truesize, places the flow on `new_flows`, and drops from the fattest flow while packet or memory limits are exceeded. Dequeue rotates between new and old flow lists using deficit round robin, calls the includer's dequeue callback, subtracts skb length from deficit, and removes empty flows. Reset and filtering walk queues, remove matching skbs, and invoke the includer's free callback.

## Dependencies
Depends on `net/fq.h`, skb list helpers, bitmaps, kvzalloc/kvfree, reciprocal scaling, lockdep assertions, and list primitives.

## Integration Points
Included by concrete queueing implementations that want compiled-in static helpers without exporting a generic module ABI. It integrates with implementation-specific freeing, filtering, and tin dequeue policy through callback typedefs.

## Risks
All mutable helpers assert `fq->lock` is held; missing locking can corrupt lists and counters. `fq_reset()` frees flow storage, so callers must not reuse flow pointers afterward. Fattest-flow dropping removes up to half a queue capped at 32 packets, which affects latency and fairness under memory pressure.

## Test/Build Signals
Signals include successful compilation in includers, lockdep cleanliness, no WARNs after tin reset, queue/memory counters returning to zero, and fairness tests showing rotation across new and old flow lists.
