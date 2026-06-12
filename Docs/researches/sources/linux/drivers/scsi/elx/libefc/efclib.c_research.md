# Research: sources/linux/drivers/scsi/elx/libefc/efclib.c

## Purpose
Initializes and destroys the core libefc object resources: global locks/lists, remote-node mempool, node service-parameter DMA pool, ELS IO pool, and globally pending held frames.

## Important APIs/Data Structures
- `efcport_init` initializes `efc->lock`, `vport_list`, global pending-frame list/lock, and creates `node_pool`, `node_dma_pool`, and `els_io_pool`.
- `efc_purge_pending` drains `efc->pend_frames` under `pend_frames_lock` and frees each sequence through `tt.hw_seq_free`.
- `efcport_destroy` purges pending frames and destroys the ELS IO pool, node pool, and node DMA pool.

## Control Flow
Initialization is staged: node pool, node DMA pool, then ELS IO pool. Failure after node DMA pool creation should clean prior allocations. Destruction first frees any globally held frames, then destroys pools.

## Dependencies
Depends on kernel mempool, DMA pool, spinlock, list, and module/kernel facilities. It also depends on `efc.h`, `EFC_MAX_REMOTE_NODES`, `NODE_SPARAMS_SIZE`, `EFC_ELS_IO_POOL_SZ`, and the backend `tt.hw_seq_free` callback.

## Integration Points
`efc_node.c` allocates nodes from `node_pool` and service-parameter buffers from `node_dma_pool`. `efc_els.c` allocates `efc_els_io_req` objects from `els_io_pool`. `efc_domain.c` adds frames to `efc->pend_frames` when frames must be held before domain readiness.

## Risks
If ELS IO pool creation fails, the listed code returns without destroying `node_dma_pool`, which is a resource-leak risk. `efcport_destroy` assumes pools were successfully created; partial initialization failure cleanup paths need careful caller handling. Pending frame purge assumes `tt.hw_seq_free` is valid.

## Test/Build Signals
Build should validate all pool constants and object sizes. Runtime tests should inject allocation failures at each stage, verify no leaks, call destroy after successful init, and confirm held frames are freed during teardown.
