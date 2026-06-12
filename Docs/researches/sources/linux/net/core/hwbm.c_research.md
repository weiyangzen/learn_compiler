# Research: sources/linux/net/core/hwbm.c

## Purpose
`hwbm.c` supports hardware buffer manager pools. It allocates, constructs, frees, and bulk-adds buffers for drivers that manage receive buffers through a hardware-backed pool abstraction.

## Important APIs/Data Structures
Exported APIs are `hwbm_buf_free()`, `hwbm_pool_refill()`, and `hwbm_pool_add()`. The key data structure is `struct hwbm_pool`, which supplies `frag_size`, current `buf_num`, maximum `size`, a `buf_lock` mutex, and an optional `construct` callback used to hand a freshly allocated buffer to the pool/driver.

## Control Flow
`hwbm_buf_free()` frees buffers according to size: page-sized or smaller buffers use `skb_free_frag()`, larger buffers use `kfree()`.

`hwbm_pool_refill()` allocates one buffer using `netdev_alloc_frag()` for small fragments or `kmalloc()` for larger buffers. If allocation fails it returns `-ENOMEM`. If the pool has a `construct` callback, the callback is invoked with the pool and buffer; callback failure frees the buffer and also returns `-ENOMEM`. A successful construct means ownership has moved to the pool/driver.

`hwbm_pool_add()` locks the pool, rejects already-full pools, rejects requests that exceed pool capacity, checks arithmetic overflow, then loops calling `hwbm_pool_refill()` until either the requested number is added or refill fails. It increments `buf_num` by the number actually added, logs debug information, unlocks, and returns the count.

## Dependencies
The implementation depends on skb fragment allocation/freeing, slab allocation, printk logging, and the pool mutex. It assumes the `construct` callback handles hardware or driver-specific insertion of the buffer into the pool.

## Integration Points
Network drivers using `struct hwbm_pool` call these helpers to prefill or replenish hardware-managed receive buffers. The construct callback is the integration boundary where a generic allocation becomes a driver-visible hardware buffer.

## Risks
`hwbm_pool_refill()` treats construct failure as `-ENOMEM` regardless of the underlying reason, so callers cannot distinguish hardware programming failure from allocation failure. `hwbm_pool_add()` returns a count rather than a negative error in most capacity and partial-failure cases, so callers must interpret zero or short counts carefully. The pool's `buf_num` is only updated after the refill loop, which is correct under the mutex but assumes construct success has already transferred each buffer into real pool state.

## Test/Build Signals
Build coverage comes through exported GPL symbols. Validation should include small and large buffer allocation paths, construct success and failure, pool-full rejection, over-capacity request rejection, overflow guard behavior, partial refill after allocation failure, and concurrent callers serialized by `buf_lock`.
