# Research: sources/linux/drivers/tee/optee/protmem.c

## Purpose
`protmem.c` implements OP-TEE dynamic protected-memory pools for TEE DMA-buf heaps. It queries secure-world protected-memory requirements, lends a contiguous DMA allocation to OP-TEE, subdivides it with a gen_pool, and reclaims it when no allocations remain.

## Important APIs/Data Structures
The main data structure is `struct optee_protmem_dyn_pool`, embedding `struct tee_protmem_pool` plus a `gen_pool`, OP-TEE pointer, memory attributes, use case, backing `tee_shm`, refcount, and mutex. Public API `optee_protmem_alloc_dyn_pool()` returns a configured protected-memory pool. Pool ops are `alloc`, `free`, `update_shm`, and `destroy_pool`.

## Control Flow
Pool creation queries `OPTEE_MSG_CMD_GET_PROTMEM_CONFIG`, first for required memory-attribute count and then for actual attributes if needed, sets the TEE DMA mask, and records minimum size. First allocation lazily allocates DMA memory, lends it through `optee->ops->lend_protmem()`, creates a gen_pool over the protected physical range, and increments a refcount. Alloc returns a one-entry scatterlist and offset into the parent protected memory. Free returns the range to the gen_pool and drops the refcount; the final put destroys the pool, reclaims protected memory, and releases the backing shared memory.

## Dependencies
It depends on Linux genalloc, scatterlist, refcount and mutex helpers, TEE protected-memory pool APIs, DMA-capable TEE SHM allocation, and ABI-specific `lend_protmem`/`reclaim_protmem` operations.

## Integration Points
`smc_abi.c` and `ffa_abi.c` call `optee_protmem_alloc_dyn_pool()` when secure-world capabilities advertise dynamic protected memory, then register the returned pool as a TEE DMA heap.

## Risks
The file contains a TODO about unmapping memory before lending; platforms without EL2 protection support may risk kernel access to protected memory. Refcount and gen_pool teardown must remain balanced or memory can remain inaccessible or be reclaimed while exported. Alignment/min-size values come from secure world and must be trusted carefully.

## Test/Build Signals
Runtime signals include successful protected-memory config query, DMA mask setting, heap registration, first-use lending, allocation/free from the gen_pool, final reclaim, and no refcount warning on backing `tee_shm`. Build requires TEE DMA-buf heap/protected-memory infrastructure.
