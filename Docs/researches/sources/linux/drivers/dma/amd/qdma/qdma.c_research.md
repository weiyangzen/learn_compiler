# Research: sources/linux/drivers/dma/amd/qdma/qdma.c

## Purpose
This file implements the Linux dmaengine driver for AMD's Queue-based DMA (QDMA) block in memory-mapped mode. It turns hardware queues into dmaengine channels, programs queue and interrupt contexts through the device's indirect context interface, manages descriptor rings for host-to-card and card-to-host traffic, and completes dmaengine transactions from interrupt aggregation rings.

## Important APIs and data structures
- `struct qdma_device`: top-level driver state tying together the platform device, regmap, queue arrays, interrupt ring state, hardware register metadata, and dmaengine registration.
- `struct qdma_queue`: per-direction/per-queue dmaengine channel state, including `virt_dma_chan`, coherent descriptor ring, producer/consumer indices, and deferred descriptor pointers.
- `struct qdma_mm_vdesc`: software transaction wrapper holding the dmaengine virtual descriptor, source scatterlist progress, destination device address, queue state, and pending hardware descriptor count.
- `struct qdma_intr_ring`: coherent interrupt aggregation ring plus software color/index tracking used by queue IRQ handlers.
- Context helpers: `qdma_prog_context()`, `qdma_context_cmd_execute()`, `qdma_prep_sw_desc_context()`, `qdma_prep_intr_context()`, and `qdma_prep_fmap_context()` abstract the device's context register protocol.
- dmaengine hooks: `qdma_alloc_queue_resources()`, `qdma_free_queue_resources()`, `qdma_prep_device_sg()`, `qdma_device_config()`, `qdma_issue_pending()`, and `qdma_tx_submit()`.
- IRQ paths: `qdma_error_isr()` handles global error status and rearms error interrupts; `qdma_queue_isr()` consumes aggregation ring entries, advances cookies, refills hardware rings, and updates interrupt CIDX.

## Control flow
Probe starts in `amd_qdma_probe()`: it allocates `qdma_device`, extracts IRQ layout from platform data/resources, maps registers through regmap, verifies the hardware identifier, reads queue/function information, builds queue structures for both directions, programs global function-map state and ring size, enables both MM engines, initializes interrupt aggregation rings, and finally registers the dmaengine device.

Per-channel resource allocation happens lazily in `qdma_alloc_queue_resources()`. That path clears any stale queue context, allocates a coherent descriptor ring, assigns the queue to an interrupt ring, writes the software descriptor context, and resets producer/consumer indices. `qdma_free_queue_resources()` tears this back down and clears queue contexts again.

Transaction submission is split across `qdma_prep_device_sg()`, `qdma_tx_submit()`, and `qdma_issue_pending()`. Preparation snapshots the current slave config address into a `qdma_mm_vdesc`. Submit assigns the cookie, moves the descriptor to the submitted list, and opportunistically converts scatterlist segments into hardware descriptors through `qdma_fill_pending_vdesc()` and `qdma_hw_enqueue()`. Issue-pending promotes a prepared virtual descriptor to `issued_vdesc` and arms the hardware producer index with `qdma_xfer_start()`.

Completion is interrupt-driven. `qdma_queue_isr()` walks the coherent interrupt ring until the color bit changes, decodes queue ID and direction, computes how many hardware descriptors completed, retires one or more virtual descriptors with `vchan_cookie_complete()`, refills additional pending descriptors if ring space freed up, restarts the queue if more work is ready, and then publishes the updated interrupt consumer index back to hardware.

## Dependencies
- Linux dmaengine core and `virt-dma` for cookie tracking, queueing, and channel registration.
- `regmap` for MMIO register and indirect context accesses.
- `dma-mapping` / coherent DMA allocation for queue descriptor rings and interrupt rings.
- Platform data from `linux/platform_data/amd_qdma.h`, especially `max_mm_channels`, `device_map`, `irq_index`, and the DMA-capable parent device used for coherent allocations.
- Platform IRQ resources, where one vector is reserved for global errors and the remaining vectors back interrupt aggregation rings.

## Integration points
- Exposes a `platform_driver` named `amd-qdma`.
- Registers a dmaengine device advertising `DMA_SLAVE` and `DMA_PRIVATE` with both `DMA_MEM_TO_DEV` and `DMA_DEV_TO_MEM` directions.
- Uses the dmaengine filter map supplied in platform data so clients can request queues with `qdma_filter_fn()`.
- Depends on queue and interrupt context layout tables from `qdma.h`; this file is tightly coupled to those register-field definitions.

## Risks
- The driver only reports `dma_cookie_status` for `device_tx_status`; it does not compute transfer residue, so clients needing accurate in-flight byte counts will not get them.
- Queue progress depends on correct producer/consumer accounting across both software and hardware. Bugs in `pending_descs`, `pidx`, or `cidx` handling could stall a queue or complete the wrong cookie.
- Interrupt ring handling assumes the decoded queue ID is valid and that interrupt entries arrive in-order; malformed hardware state would corrupt completion tracking.
- Queue context programming is serialized with `ctxt_lock`, but comments note that reading or modifying enabled queue contexts is unsafe. Any misuse around live queues would be difficult to debug.
- The implementation is MM-only; stream-mode or additional QDMA features are not modeled here.

## Test/build signals
- Build-time signals: `module_platform_driver(amd_qdma_driver)`, `MODULE_DESCRIPTION`, and direct use of dmaengine/regmap APIs indicate this is intended as a normal in-tree kernel driver.
- Runtime success signals are probe completion, successful `dma_async_device_register()`, coherent ring allocation, and successful IRQ registration for both error and queue vectors.
- Negative-path signals include explicit `-EBUSY` when a queue context is already enabled, probe failure on hardware identifier mismatch, and error logs when context commands time out or IRQ CIDX/PIDX writes fail.
