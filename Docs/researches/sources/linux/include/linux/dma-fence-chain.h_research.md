# Research: sources/linux/include/linux/dma-fence-chain.h

## Purpose
This header defines chained dma fences, a container for ordered fence timelines where each node points to a previous fence and an optional current fence.

## Important APIs/Data Structures
`struct dma_fence_chain` embeds `struct dma_fence`, stores a previous chain pointer, a current fence pointer, a sequence number, and a spinlock. APIs include chain initialization, walking with `dma_fence_chain_walk()`, sequence lookup with `dma_fence_chain_find_seqno()`, and the `dma_fence_chain_for_each` iterator.

## Control Flow
Producers initialize a chain node with a previous fence, current fence, sequence number, and timestamp. Consumers walk from the head through prior nodes to find the relevant fence or sequence point.

## Dependencies
It depends on the base dma-fence API and the exported `dma_fence_chain_ops` used to identify chain containers.

## Integration Points
Fence chains integrate with reservation objects and GPU scheduling paths that need compact representation of a timeline of fence updates.

## Risks
Walking must handle signaled and released nodes under RCU/reference rules. Sequence lookup must be used on fences from the same logical timeline.

## Test/Build Signals
Signals include chain walk over nested chains, sequence-number lookup, release ordering, and unwrapping behavior through generic dma-fence container helpers.
