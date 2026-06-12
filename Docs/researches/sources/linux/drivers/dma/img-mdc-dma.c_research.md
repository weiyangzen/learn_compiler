# Research: sources/linux/drivers/dma/img-mdc-dma.c

## Purpose
This file implements the DMAengine driver for the Imagination Technologies Multi-threaded DMA Controller (MDC), including memcpy, slave scatter-gather, and cyclic modes. It builds hardware list descriptors in a DMA pool, issues them through per-channel registers, handles per-channel interrupts, and integrates with runtime and system power management.

## Important APIs/Data Structures
- `struct mdc_dma` is the controller-level state: MMIO base, clock, descriptor pool, regmap for peripheral routing, runtime limits, and `dma_device`.
- `struct mdc_chan` is the per-channel state with `virt_dma_chan`, active descriptor, IRQ, routing/per-thread info, and slave config.
- `struct mdc_tx_desc` wraps a `virt_dma_desc` plus a linked list of hardware list descriptors, bookkeeping for cyclic completion, and transfer-size accounting.
- `struct mdc_hw_list_desc` mirrors the hardware node format programmed into the controller.
- DMAengine hooks include `mdc_prep_dma_memcpy()`, `mdc_prep_slave_sg()`, `mdc_prep_dma_cyclic()`, `mdc_issue_pending()`, `mdc_tx_status()`, `mdc_terminate_all()`, and `mdc_slave_config()`.
- SoC-specific routing is abstracted behind `struct mdc_dma_soc_data` with Pistachio implementations for enable/disable channel routing.

## Control Flow
- Descriptor preparation allocates a software descriptor and one or more hardware list nodes from a DMA pool, splitting long transfers at `mdma->max_xfer_size`.
- `mdc_list_desc_config()` populates each node with interrupt-enable bits, thread routing, source/destination addresses, transfer length, width fields, and burst-size decisions derived from bus width and slave config.
- `mdc_prep_dma_cyclic()` links the final node back to the first node to form a ring and records the number of list commands per period for callback pacing.
- `mdc_issue_pending()` calls `mdc_issue_desc()` when the virtual DMA queue has work and the channel is idle; `mdc_issue_desc()` programs channel registers, enables SoC routing, writes the list head address, and sets list-enable bits.
- `mdc_chan_irq()` acknowledges newly observed list events via `mdc_get_new_events()`. The first event only means the list loaded; later events advance completion count, trigger cyclic callbacks at period boundaries, and complete one-shot descriptors before issuing the next queued transfer.
- `mdc_tx_status()` computes residue either from queued descriptors or by reading `MDC_CMDS_PROCESSED` and `MDC_ACTIVE_TRANSFER_SIZE` for the active transfer.
- Probe reads global capabilities, configures DMAengine callbacks and supported widths/directions, requests one IRQ per channel, creates the descriptor pool, enables runtime PM, registers the DMAengine device, and registers the OF DMA controller.

## Dependencies
- Uses Linux DMAengine core plus `virt-dma`.
- Depends on clocks, runtime PM, MMIO accessors, DMA pools, IRQs, OF DMA controller registration, and a syscon/regmap for platform-specific channel routing.
- Uses device tree match data to select SoC routing hooks and properties like `dma-channels` and `img,max-burst-multiplier`.

## Integration Points
- The OF xlate function expects three cells and binds a DMA request to an MDC channel, recording peripheral route and execution thread.
- Runtime PM is tied to channel resource allocation and release, so users of the DMAengine API indirectly control clocking.
- SoC-specific enable/disable hooks program peripheral-DMA routing outside the MDC block itself, which is necessary for real hardware traffic.
- The driver registers standard DMAengine capabilities (`DMA_SLAVE`, `DMA_PRIVATE`, `DMA_CYCLIC`, `DMA_MEMCPY`) for subsystem clients.

## Risks
- Residue computation for active transfers depends on careful double-reading of `MDC_CMDS_PROCESSED`; off-by-one errors around the “command list loaded” event are explicitly handled but still subtle.
- Cyclic operation assumes the ring and callback cadence remain synchronized with `list_period_len`; incorrect splitting could produce mistimed callbacks.
- `max_xfer_size` is intentionally reduced below the hardware maximum to avoid ambiguity in `MDC_ACTIVE_TRANSFER_SIZE`; callers expecting the full nominal size would be surprised.
- Probe requests one IRQ per channel and stores channels in a fixed array sized for 32 channels, so the device tree and hardware-reported channel counts must stay within that bound.

## Test/Build Signals
- Build signals include successful registration as platform driver `img-mdc-dma` and use of `virt-dma`.
- Runtime signals include the probe log reporting channel and thread counts, IRQ debug messages per channel, warnings for IRQs without an active descriptor, and correct DMAengine registration.
- Suspend-late returning `-EBUSY` when a descriptor is active is an explicit runtime check that channels are quiescent before system sleep.
