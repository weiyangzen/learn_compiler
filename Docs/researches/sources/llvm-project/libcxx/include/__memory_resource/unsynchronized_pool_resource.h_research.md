# Research: sources/llvm-project/libcxx/include/__memory_resource/unsynchronized_pool_resource.h

## Purpose

Declares the non-thread-safe PMR pool resource that groups allocations into fixed-size pools and an ad hoc pool for out-of-band sizes.

## Important APIs/data structures

Key APIs are constructors, destructor, `release`, `upstream_resource`, `options`, and virtual overrides. Internals include nested `__fixed_pool`, `__adhoc_pool`, chunk footer metadata, pool array pointers, option storage, and helper methods for allocating/deallocating through pools.

## Control flow

Requests are mapped to a fixed pool when size and alignment fit configured pool classes; otherwise they use the ad hoc pool. Pools obtain chunks from the upstream resource and split them into blocks. `release` returns all chunks upstream and resets pool state. Equality is identity-based.

## Dependencies

Depends on `memory_resource`, `pool_options`, fixed-size types, and PMR ABI exports. Concrete pool algorithms are implemented in the associated library source.

## Integration points

Used directly by callers that can provide external synchronization and indirectly by `synchronized_pool_resource`, which wraps it with a mutex.

## Risks

Not thread safe by design. Pool class selection, alignment, chunk metadata, and upstream release must remain consistent or allocations can be returned to the wrong pool or leaked. Option normalization is another source of edge-case bugs.

## Test/build signals

Build signals include PMR pool tests and ABI checks. Runtime signals include reuse of deallocated blocks, correct handling of large requests through the ad hoc path, release returning all upstream allocations, and documented data-race avoidance by callers.
