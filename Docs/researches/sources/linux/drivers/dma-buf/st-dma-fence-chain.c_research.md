# Research: sources/linux/drivers/dma-buf/st-dma-fence-chain.c

## Purpose
Implements selftests for `dma_fence_chain`, stressing sequence-number lookup, garbage collection of signaled chain nodes, signaling order, waiting behavior, and concurrent lookup/signaling races.

## Important APIs/data structures
- Mock fence allocator backed by `slab_fences`
- Helper structures:
  - `struct fence_chains`
  - `struct find_race`
- Core helpers:
  - `fence_chains_init()`
  - `fence_chains_fini()`
  - `mock_chain()`
- Subtests:
  - `find_seqno`
  - `find_signaled`
  - `find_out_of_order`
  - `find_gap`
  - `find_race`
  - `signal_forward`
  - `signal_backward`
  - `wait_forward`
  - `wait_backward`
  - `wait_random`
- Top-level entry: `dma_fence_chain()`

## Control flow
The file builds synthetic fence chains of configurable length and then runs targeted behaviors against them. Lookup tests verify that `dma_fence_chain_find_seqno()` lands on the expected chain node across linear, gapped, and partially signaled timelines. Race testing launches one thread per CPU to repeatedly look up random sequence numbers while signaling random chain members. Waiting tests spawn a waiter thread on the tail and then signal the underlying fences in forward, backward, or randomized order.

The top-level entry initializes an RCU-safe slab cache for mock fences, runs all subtests, and then destroys the cache.

## Dependencies
- Fence core, fence-chain API, kthreads, randomness, VM allocation helpers, and the shared selftest harness.

## Integration points
- Validates traversal and signaling behavior implemented in `dma-fence-chain.c`.
- One of the top-level DMA-BUF selftests listed in `selftests.h`.

## Risks
- Large `CHAIN_SZ` and CPU-count-scaled race testing can make failures timing-dependent and difficult to reproduce.
- The tests rely on exact chain seqno semantics; changes in core chain policy will need synchronized test updates.

## Test/build signals
- Build signal: only compiled into the selftest bundle.
- Runtime signal: logs `sizeof(struct dma_fence_chain)` and reports completed race cycles.
- Functional signal: covers forward/backward/random signaling and seqno lookup edge cases.
