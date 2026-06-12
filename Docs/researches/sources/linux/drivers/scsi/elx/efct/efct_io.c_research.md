# Research: sources/linux/drivers/scsi/elx/efct/efct_io.c

## Purpose

`efct_io.c` implements the software IO object pool used by the EFCT SCSI target path. It allocates a fixed pool of `struct efct_io`, each with a response DMA buffer and software SGL array, hands objects to SCSI/session code, returns them to a freelist, and provides lookup for active target IOs by FC exchange tags.

## Important APIs/Data Structures

- Private `struct efct_io_pool`: owns `struct efct *`, a spinlock, allocated IO count, fixed `ios[EFCT_NUM_SCSI_IOS]`, and freelist.
- `efct_io_pool_create()`: allocates the pool, `EFCT_NUM_SCSI_IOS` IO objects, each response buffer, and each software SGL array.
- `efct_io_pool_free()`: frees SGLs and response DMA buffers, then clears `efct->xport->io_pool`.
- `efct_io_pool_io_alloc()`: removes an IO from the freelist, resets volatile fields, and updates xport allocation counters.
- `efct_io_pool_io_free()`: returns an IO to the freelist, releases any associated HW IO, and updates counters.
- `efct_io_find_tgt_io()`: scans a target node active-IO list by OX_ID and optional RX_ID, taking a kref on a matching IO.

## Control Flow

The transport attach path creates the IO pool after hardware setup establishes the SGL count. Each IO is tagged by array index and preallocated with `SCSI_RSP_BUF_LENGTH` coherent DMA for FCP responses and a `num_sgl` software SGL array.

Allocation locks the pool, removes the first freelist entry, unlocks, and initializes fields that are reused across commands: type markers, HW IO pointer, transfer counters, task tags, display name, sequence flags, timeout, and free state. Freeing locks the pool, detaches `io->hio`, marks the IO free, relinks it to the freelist, unlocks, and only then frees the HW IO through `efct_hw_io_free()` if present.

ABTS/TMF paths call `efct_io_find_tgt_io()` to find an active command on `node->active_ios`. A successful lookup increments the IO kref before returning, so callers can safely notify target core or abort hardware without racing immediate software IO free.

## Dependencies

This file depends on `efct_driver.h`, `efct_hw.h`, and `efct_io.h`. It uses Linux DMA coherent allocation against `efct->pci->dev`, spinlocks, lists, krefs, and xport atomic counters. It calls `efct_hw_io_free()` to release hardware exchange objects attached to software IOs.

## Integration Points

- `efct_xport_attach()` creates the pool and `efct_xport_free()` frees it.
- `efct_scsi_io_alloc()` and abort code allocate software IOs from this pool.
- `_efct_scsi_io_free()` and abort completion paths return IOs to this pool.
- `efct_unsol.c` uses `efct_io_find_tgt_io()` to match ABTS frames to active target IOs.

## Risks

- Pool size is fixed at `EFCT_NUM_SCSI_IOS`; exhaustion must be handled by task-set-full/busy responses upstream.
- Freeing an IO with an attached HW IO can trigger asynchronous HW refcount/list behavior; callers must not reuse stale `io->hio`.
- `efct_io_pool_free()` frees per-IO resources but relies on higher layers to have drained active users first.
- `efct_io_find_tgt_io()` depends on active list integrity and correct OX_ID/RX_ID population.
- Allocation failure partway through pool creation calls pool free; fields must be sufficiently initialized for cleanup.

## Test/Build Signals

Build coverage should catch structure visibility between `efct_io.c`, `efct_io.h`, and `efct_scsi.c`. Runtime signals include correct `io_active_count`, `io_total_alloc`, and `io_total_free` counters, successful busy response when exhausted, no "IO already freed" warnings, and ABTS lookup finding active IOs by OX_ID/RX_ID.
