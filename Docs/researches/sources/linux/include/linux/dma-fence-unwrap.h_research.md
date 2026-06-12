# Research: sources/linux/include/linux/dma-fence-unwrap.h

## Purpose
This header provides helpers to flatten dma-fence containers such as arrays and chains into individual fences.

## Important APIs/Data Structures
`struct dma_fence_unwrap` stores iteration state, including a chain cursor and array cursor. `dma_fence_unwrap_first()` and `dma_fence_unwrap_next()` drive iteration. `dma_fence_unwrap_for_each` is the public loop macro. `dma_fence_unwrap_merge()` merges multiple fences after unwrapping and de-duplicating with `dma_fence_dedup_array()`.

## Control Flow
A caller starts with a head fence, obtains the first leaf fence, and advances until no leaves remain. Merge helpers accept a variable number of fences, flatten containers, remove duplicates, and return a merged fence representation.

## Dependencies
It depends on `dma-fence.h`, `dma-fence-array.h`, and `dma-fence-chain.h` behavior.

## Integration Points
It is used by synchronization code that wants to wait on or merge all concrete dependencies without caring whether callers supplied a plain fence, array, chain, or nested container.

## Risks
Iteration assumes stable fence references while traversing. Merge allocation can fail, and duplicate removal must not drop semantically distinct fences from different contexts.

## Test/Build Signals
Signals include flattening plain fences, arrays, chains, nested containers, duplicate fences, and merge error paths.
