# Research: sources/linux/drivers/crypto/inside-secure/safexcel_ring.c

## Purpose
This file provides the low-level descriptor ring management used by the Safexcel crypto driver. It allocates command/result rings, maintains producer/consumer pointers, selects rings for load distribution, and fills common fields for command and result descriptors.

## Important APIs/data structures
- `safexcel_init_ring_descriptors()` allocates coherent DMA memory for command rings, command shadow/token rings, and result rings, then pre-populates command descriptors with shadow-token DMA addresses.
- `safexcel_select_ring()` uses `priv->ring_used` to distribute requests across the configured hardware rings.
- `safexcel_ring_next_cwptr()`, `safexcel_ring_next_rwptr()`, and `safexcel_ring_next_rptr()` implement circular producer/consumer pointer movement with full/empty detection.
- `safexcel_ring_curr_rptr()`, `safexcel_ring_first_rdr_index()`, and `safexcel_ring_rdr_rdesc_index()` expose ring position helpers used by higher layers for bookkeeping.
- `safexcel_ring_rollback_wptr()` unwinds producer pointer movement when descriptor construction fails mid-request.
- `safexcel_add_cdesc()` and `safexcel_add_rdesc()` fill common descriptor headers, DMA addresses, segment flags, packet length, context pointers, and pessimistic error defaults.

## Control flow
- Driver setup calls `safexcel_init_ring_descriptors()` once per hardware ring set to allocate and initialize the descriptor memory layout expected by the engine.
- During request submission, higher-level cipher/hash code calls `safexcel_add_cdesc()` and `safexcel_add_rdesc()` repeatedly; those helpers first reserve ring space through the `*_next_*wptr()` helpers, then write descriptor fields into the reserved slot.
- If the higher layer encounters an error after reserving one or more descriptors, it calls `safexcel_ring_rollback_wptr()` to undo the producer-side allocations in reverse order.
- Completion handling uses `safexcel_ring_next_rptr()` to advance the result ring consumer pointer as descriptors are retired.

## Dependencies
- DMA coherent allocation via `dmam_alloc_coherent()`.
- Shared hardware layout definitions from `"safexcel.h"`: ring structs, descriptor structs, offsets, option bits, result-token formats, and `EIP197_DEFAULT_RING_SIZE`.
- Atomic and pointer arithmetic facilities from the kernel.

## Integration points
- This file is the common descriptor allocator used by both the Safexcel cipher and hash engines.
- The preloaded shadow-token DMA addresses in command descriptors are relied on by higher-level token builders in the cipher/hash files.
- The full/empty checks determine whether upper layers return backpressure errors like `-ENOMEM` when rings are saturated.

## Risks
- Ring pointer arithmetic is performance-critical and easy to get wrong; any off-by-one bug would corrupt descriptor ownership or make the engine read stale data.
- `safexcel_add_cdesc()` forces `packet_length` to be nonzero for first descriptors because zero can hang older hardware, so callers depend on this workaround for safety.
- Result descriptors are initialized to an error state on purpose; if hardware or completion logic fails to clear/check those fields correctly, false-negative or false-positive error handling can occur.

## Test/build signals
- There are no explicit tests in this file.
- Strong runtime signals are the consistent use of `ERR_PTR(-ENOMEM)` or `ERR_PTR(-ENOENT)` for ring-pressure and empty-ring conditions, which upper layers check.
- Successful system behavior depends on coherent-DMA allocation succeeding and on higher-level descriptor consumers observing correct result indices and pointer advancement.
