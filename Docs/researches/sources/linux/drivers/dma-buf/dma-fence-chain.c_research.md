# Research: sources/linux/drivers/dma-buf/dma-fence-chain.c

## Purpose
Implements `dma_fence_chain`, a timeline-style container that links fences into a sequence and provides traversal, seqno lookup, signaling propagation, garbage collection of completed chain nodes, and deadline forwarding.

## Important APIs/data structures
- `dma_fence_chain_walk()`
- `dma_fence_chain_find_seqno()`
- `dma_fence_chain_init()`
- `const struct dma_fence_ops dma_fence_chain_ops`
- Internal helpers:
  - `dma_fence_chain_get_prev()`
  - `dma_fence_chain_enable_signaling()`
  - `dma_fence_chain_release()`

## Control flow
The chain stores a contained fence and an RCU-protected pointer to the previous node. Traversal with `dma_fence_chain_walk()` walks backwards, garbage-collecting already signaled nodes by replacing `prev` pointers with older predecessors and dropping references.

`dma_fence_chain_find_seqno()` starts from a chain head and walks backwards until it finds the node responsible for a requested sequence number or determines the request is invalid. Enabling signaling iterates the chain until it can register a callback on the first unsignaled contained fence; callback execution queues IRQ work, which rearms signaling or signals the chain head if no pending fence remains.

Release manually unlinks recursive chain structure as far as possible before dropping references, specifically to avoid recursive destruction and possible stack overflow.

## Dependencies
- `<linux/dma-fence-chain.h>` and the core fence subsystem.
- RCU, IRQ work, and lockdep.

## Integration points
- Used by fence-unwrapping and merge logic to represent ordered fence sequences.
- Exposes an ops table that lets generic fence code wait, describe, and set deadlines on chains.

## Risks
- Recursive container topology is intentionally constrained; the contained fence must not itself be a chain.
- Correctness depends heavily on RCU-safe pointer replacement and reference management.
- Seqno semantics are subtle when chains reuse context versus allocate a new context.

## Test/build signals
- Build signal: part of the core DMA-BUF object set.
- Test signal: extensively exercised by `st-dma-fence-chain.c`, including seqno lookup, race, and wait cases.
- Debug signal: custom lockdep class is assigned to reflect nested callback locking.
