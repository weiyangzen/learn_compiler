# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runq.c

## Purpose
Implements allocation and destruction for FIFO runqueue objects, which model PBDMA/runqueue units associated with a FIFO engine.

## Important APIs/Data Structures
`nvkm_runq_new()` allocates `struct nvkm_runq`, assigns `fifo->func->runq` as the function table, records the parent FIFO and PBDMA ID, and appends it to `fifo->runqs`. `nvkm_runq_del()` removes the list node and frees the object.

## Control Flow
Creation is linear: allocate zeroed memory, initialize fields, link into the FIFO runqueue list, return the object or `NULL` on allocation failure. Deletion unlinks and frees with no hardware teardown; generation-specific init/interrupt/idle callbacks are called elsewhere.

## Dependencies
Depends on `runq.h` for the structure definition and `priv.h` for `struct nvkm_fifo` and its function table. Uses kernel list and allocation helpers via local headers.

## Integration Points
FIFO constructors that support runqueues call `nvkm_runq_new()` for each PBDMA/runqueue ID. Runlist recovery in `runl.c` later uses `runq->func->idle()` when preempt support requires PBDMAs to drain. FIFO interrupt handlers dispatch through runqueue function tables.

## Risks
The function table is copied from `fifo->func->runq`; constructing a runqueue without a valid runqueue callback set would leave later users vulnerable to null callback use. Deletion assumes the object is linked and not referenced by active recovery/interrupt code.

## Test/Build Signals
Build signals are simple linkage of `nvkm_runq_new()`/`nvkm_runq_del()`. Runtime signals include correct runqueue list population, per-PBDMA logging IDs, and clean teardown with no list corruption.
