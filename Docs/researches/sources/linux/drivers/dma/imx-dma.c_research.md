# Research: sources/linux/drivers/dma/imx-dma.c

## Purpose
This file implements the legacy Freescale i.MX DMAengine driver for i.MX1/i.MX21/i.MX27-class DMA hardware. It supports memcpy, slave scatter-gather, cyclic audio-style transfers, and interleaved 2D transfers using a software-managed descriptor pool backed by hardware channel registers.

## Important APIs/Data Structures
- `struct imxdma_engine` is the controller-level object: MMIO base, clocks, IRQs, 2D slot state, spinlock, DMAengine device, and 16 channels.
- `struct imxdma_channel` stores per-channel free/queued/active descriptor lists, request line config, watermark and bus-width config, tasklet/watchdog, and cached CCR values.
- `struct imxdma_desc` is the software descriptor with transfer type, addresses, length, SG pointer, and DMAengine callback state.
- Preparation paths: `imxdma_prep_slave_sg()`, `imxdma_prep_dma_cyclic()`, `imxdma_prep_dma_memcpy()`, and `imxdma_prep_dma_interleaved()`.
- Runtime paths: `imxdma_issue_pending()`, `imxdma_xfer_desc()`, `dma_irq_handler()`, `imxdma_tasklet()`, `imxdma_terminate_all()`, and `imxdma_tx_submit()`.
- Configuration helpers: `imxdma_config()`, `imxdma_config_write()`, `imxdma_sg_next()`, and `imxdma_enable_hw()/disable_hw()`.

## Control Flow
- Channel resources allocate up to `IMXDMA_MAX_CHAN_DESCRIPTORS` prebuilt software descriptors into the free list.
- Prep functions borrow the first free descriptor, fill mode-specific state, and return the embedded `dma_async_tx_descriptor`.
- `imxdma_tx_submit()` assigns a cookie and moves the descriptor from the free list to the queue.
- `imxdma_issue_pending()` starts the first queued descriptor when no descriptor is active.
- `imxdma_xfer_desc()` translates each descriptor type into hardware register programming:
- memcpy and interleaved use SAR/DAR/CNTR plus optional 2D slot setup.
- slave SG and cyclic configure FIFO-vs-memory CCRs and prime the first scatterlist segment through `imxdma_sg_next()`.
- Completion interrupts go through `dma_irq_handler()`, which optionally services error status on non-i.MX1 hardware, clears `DISR`, and dispatches each asserted channel to `dma_irq_handle_channel()`.
- `dma_irq_handle_channel()` advances SG state; if more SG data remains it reprograms the next segment and optionally rearms the watchdog/hardware chaining path, otherwise it stops the channel and schedules the per-channel tasklet.
- `imxdma_tasklet()` finalizes non-cyclic descriptors, releases 2D slot ownership, recycles the descriptor to the free list, and starts the next queued transfer. Cyclic descriptors stay active and only trigger callbacks.
- Probe maps registers, enables clocks, resets and enables the DMA block, requests IRQs (one shared plus error IRQ on i.MX1 or one per channel otherwise), initializes channels, and registers the DMAengine device and optional OF DMA controller.

## Dependencies
- Uses Linux DMAengine core, tasklets, timers, platform resources, clocks, and OF DMA controller support.
- Depends on `linux/dma/imx-dma.h` for request-line metadata and peripheral-type information supplied by clients.
- Uses raw MMIO accessors and old-style tasklets/watchdogs consistent with this legacy DMA block.

## Integration Points
- The OF translator expects one cell containing the DMA request line and allocates a matching DMAengine channel through `dma_request_channel()`.
- Clients can also pass `struct imx_dma_data` through `chan->private` before channel allocation; this determines request source and transfer characteristics.
- Interleaved 2D support depends on only two global hardware 2D slots, so concurrent users compete for a scarce controller-wide resource.
- The driver registers as `imx-dma` via `platform_driver_probe()`, making it an early DMA provider for i.MX device-tree systems.

## Risks
- Descriptor management is list-based and split across IRQ context and tasklet context; incorrect ordering would leak descriptors or double-complete.
- SG progression and hardware chaining differ between i.MX1 and i.MX27 variants, including watchdog-based recovery for chained transfers. Those paths are hardware-specific and timing-sensitive.
- 2D transfer setup can fail with `-EBUSY` when no compatible slot is available, so interleaved throughput depends on global slot reuse patterns.
- `imxdma_prep_slave_sg()` validates only the first SG element’s alignment against bus width before programming the transfer, which is adequate only if callers provide uniformly aligned segments.

## Test/Build Signals
- Build signals include module registration and DMAengine callback wiring.
- Runtime signals include debug logs for descriptor issue/programming, warnings when transfers cannot be issued, and error-path logs from `imxdma_err_handler()`.
- Successful OF registration and channel allocation by consumers are external indicators that probe and filter/xlate logic are working.
