# Research: sources/linux/drivers/dma/fsl-qdma.c

## Purpose
This file implements the NXP Layerscape queue-based DMA controller as a DMAEngine memcpy provider. It manages command queues, status queues, queue/block IRQs, DMA pools for compound descriptors, and virt-dma integration for enqueueing and completion.

## Important APIs/Data Structures
- Hardware-facing descriptor model: `struct fsl_qdma_format`, helper accessors such as `qdma_desc_addr_set64()`, `qdma_ccdf_set_format()`, `qdma_ccdf_set_ser()`, and `qdma_csgf_set_len()/set_f()`.
- Runtime objects: `struct fsl_qdma_chan`, `struct fsl_qdma_queue`, `struct fsl_qdma_comp`, and `struct fsl_qdma_engine`.
- Resource management helpers: `fsl_qdma_alloc_queue_resources()`, `fsl_qdma_prep_status_queue()`, `fsl_qdma_alloc_chan_resources()`, and `fsl_qdma_free_chan_resources()`.
- Descriptor preparation/submission: `fsl_qdma_comp_fill_memcpy()`, `fsl_qdma_request_enqueue_desc()`, `fsl_qdma_prep_memcpy()`, `fsl_qdma_enqueue_desc()`, and `fsl_qdma_issue_pending()`.
- Completion/error path: `fsl_qdma_queue_transfer_complete()`, `fsl_qdma_queue_handler()`, and `fsl_qdma_error_handler()`.
- Hardware lifecycle: `fsl_qdma_halt()`, `fsl_qdma_reg_init()`, `fsl_qdma_irq_init()`, `fsl_qdma_irq_exit()`, `fsl_qdma_probe()`, and `fsl_qdma_remove()`.

## Control Flow
Probe reads DT properties such as channel count, block count, block offset, queue count, queue sizes, and status size. It allocates the engine object, per-channel objects, per-block status queues, per-block IRQ array, maps controller/status/block MMIO resources, allocates coherent command/status queues, initializes hardware registers, requests controller and per-block IRQs, and registers the DMAEngine device.

Memcpy execution is:
1. `fsl_qdma_alloc_chan_resources()` ensures a queue has DMA pools and preallocated enqueue descriptors.
2. `fsl_qdma_prep_memcpy()` obtains a free `fsl_qdma_comp` and fills command and descriptor buffers for one transfer.
3. `vchan_tx_prep()` queues the request on the channel.
4. `fsl_qdma_issue_pending()` grabs the queue lock and calls `fsl_qdma_enqueue_desc()`, which copies the prepared command into the circular command queue and rings the enqueue interface.
5. A queue IRQ fires when status queue thresholding indicates completions. `fsl_qdma_queue_transfer_complete()` drains status entries, matches them to the oldest in-flight software descriptor for that queue, sets transfer result codes on hardware errors, and completes the virt-dma cookie.

## Dependencies
- Virt-dma helper layer from `"virt-dma.h"`.
- Freescale DMA endianness macros from `"fsldma.h"`.
- OF/DT, platform, DMA mapping, IRQ, and CPU-affinity infrastructure from the core kernel.

## Integration Points
- Exposes only `DMA_MEMCPY` capability through DMAEngine.
- Uses OF properties like `queue-sizes`, `status-sizes`, `block-number`, `block-offset`, and `fsl,dma-queues` to define hardware queue topology.
- Registers as a platform driver for compatible `"fsl,ls1021a-qdma"`.

## Risks
- Completion handling assumes ordering between status entries and `comp_used` per queue; if hardware or software ordering diverges, completion matching can fail and trigger queue shutdown.
- `fsl_qdma_request_enqueue_desc()` busy-waits with microsecond delays for a free descriptor, which may be acceptable for this hardware model but is still a latency hotspot.
- The code contains an erratum workaround (`ERR010812`) and explicit queue halt logic, suggesting sensitive hardware behavior around enqueue flow control.
- Queue IRQ indexing checks `if (id < 0 && id > block_number)`, which cannot catch all invalid IDs because the conjunction is too strict.

## Test/Build Signals
- Build signals include successful linkage against virt-dma and fsldma helpers.
- Runtime signals are successful queue/resource allocation from DT, successful hardware halt/init, queue IRQ delivery, `DMA_TRANS_*` result propagation on completion errors, and successful DMAEngine registration.
- Useful failure signals include queue full/XOFF conditions, queue status errors forcing controller disable, and controller error IRQ logs with decoded fault words.
