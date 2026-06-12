# Research: sources/linux/drivers/net/ethernet/fungible/funcore/fun_queue.c

## Purpose
Implements Fungible queue allocation and operation helpers. It allocates coherent SQ/CQ/RQ rings, creates hardware SQs/CQs/RQs through admin commands, processes CQEs, gathers response data from receive queue buffers, posts doorbells, and manages per-queue IRQ registration.

## Important APIs/Data Structures
- `fun_alloc_ring_mem()`/`fun_free_ring_mem()` allocate coherent descriptor memory plus optional software state and writeback area.
- `fun_sq_create()` and `fun_cq_create()` build HCI admin commands for hardware queue creation and return doorbell addresses.
- `struct fun_queue` tracks descriptor rings, DMA addresses, IDs, indices, RQ buffers, coalescing settings, callback, and IRQ state.
- `__fun_process_cq()` and `fun_process_cq()` walk completion rings and invoke the queue callback.

## Control Flow
Queue allocation initializes IDs from the logical qid, allocates CQ then SQ rings, optionally allocates/fills RQ page buffers, computes CQE info offset, and assigns implicit admin doorbells for queue 0. RQ fill allocates one page per RQ entry and maps it from device to host. CQ processing checks phase bits, advances head, handles inline or RQ-buffer-backed response payloads, invokes the configured callback, refills consumed RQ entries, and arms the CQ interrupt through the doorbell. Queue creation helpers submit admin commands and store hardware-assigned IDs/doorbells when allocator flags are used. IRQ helpers map queue vector indices to PCI IRQ vectors and request/free Linux IRQs.

## Dependencies
Uses Linux coherent DMA, page allocation, DMA sync/map/unmap, PCI IRQ vector APIs, netdevice logging support, local `fun_dev.h`, `fun_queue.h`, and HCI request/response definitions from `fun_hci.h`.

## Integration Points
`fun_dev.c` uses these helpers to allocate and drive the admin queue. `funeth` consumes the exported queue/ring helpers for Ethernet I/O queue sets. CQ callbacks connect queue completions back to admin command completion or upper-layer queue users.

## Risks
This source copy contains a duplicated `DMA_FROM_DEVICE);` line in `fun_rq_update_pos()`, which would be a syntax/build risk. RQ data gathering must update buffer indices exactly or completions can desynchronize from posted pages. CQ processing runs in interrupt context for admin IRQs, so allocations are `GFP_ATOMIC` in scattered completion gather. Queue-depth checks protect against device maximums but callers must still choose power-of-two depths where their ring math requires it.

## Test/Build Signals
Build should validate HCI initializer macros and the duplicated-line region. Runtime signals include coherent ring allocation/free without leaks, admin queue CQ processing, RQ-backed large responses, IRQ request/free naming, SQ/CQ/RQ create commands returning doorbells, and CQ doorbell rearming after processing completions.
