# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_pool.c

## Purpose
`rxe_pool.c` implements RXE object indexing and lifetime management. It assigns RDMA object indices through xarrays, tracks references with `kref`, waits for references to drain during cleanup, and invokes type-specific cleanup callbacks.

## Important APIs/Data Structures
- `rxe_type_info[]` defines name, size, embedded `rxe_pool_elem` offset, cleanup callback, index range, and max element count for UC, PD, AH, SRQ, QP, CQ, MR, and MW pools.
- `rxe_pool_init()` initializes a pool and xarray allocation limits.
- `__rxe_add_to_pool()` attaches an already allocated object to a pool and reserves an index.
- `rxe_pool_get_index()` looks up by index and takes a reference.
- `__rxe_cleanup()`, `__rxe_get()`, `__rxe_put()`, and `__rxe_finalize()` implement destruction, reference changes, and publishing.

## Control Flow
Object creation reserves an index with `__rxe_add_to_pool()`, initializes refcount/completion, then later publishes the object with `rxe_finalize()`. Lookup loads from the xarray under RCU and uses `kref_get_unless_zero()`. Destruction erases the xarray entry, drops the creator reference, waits or delays for remaining users, calls any cleanup callback, and decrements the pool count.

## Dependencies
The file depends on xarray allocation, kernel refs and completions, RXE object structs from `rxe_verbs.h`, and capability/index constants from `rxe_param.h`.

## Integration Points
All verb objects use this pool layer through `rxe_pool.h`. Receive lookup finds QPs by QPN through `rxe_pool_get_index()`. Destroy verbs call `rxe_cleanup()` before RDMA core frees embedded objects or RXE frees standalone MRs.

## Risks
The create path reserves an index before xarray publication, so users must call `rxe_finalize()` only after full initialization. Cleanup can time out if references leak, then proceeds anyway, risking late users. AH cleanup supports atomic context with bounded busy delay, which is more fragile than completion wait.

## Test/Build Signals
Tests should create, publish, look up, and destroy every object type; destroy objects with active references; validate index range limits; and exercise AH create/destroy in atomic and sleepable modes. `rxe_pool_cleanup()` warns if an xarray is not empty.
