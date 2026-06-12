# Research: sources/linux/drivers/dma/altera-msgdma.c

## Purpose
`altera-msgdma.c` is a DMAengine driver for the Altera/Intel modular SGDMA IP. It supports memory-to-memory copies and slave scatter-gather transfers using a software descriptor pool mirrored into the hardware descriptor FIFO.

## Important APIs/Data Structures
- Descriptor types:
  - `struct msgdma_extended_desc`: exact hardware descriptor layout.
  - `struct msgdma_sw_desc`: software wrapper plus async-tx metadata and child descriptor list.
- Device state: `struct msgdma_device` with descriptor lists, MMIO bases, IRQ/tasklet, and `dma_device`.
- Key methods:
  - `msgdma_prep_memcpy()`
  - `msgdma_prep_slave_sg()`
  - `msgdma_tx_submit()`
  - `msgdma_issue_pending()`
  - `msgdma_alloc_chan_resources()` / `msgdma_free_chan_resources()`
  - `msgdma_irq_handler()` / `msgdma_tasklet()`

## Control Flow
- Probe maps named resources `csr`, `desc`, and optional `resp`, requests the IRQ, initializes descriptor lists, and registers a single DMAengine channel.
- Channel resource allocation pre-allocates `MSGDMA_DESC_NUM` software descriptors and places them on a free list.
- Prep functions carve a transfer into one or more extended descriptors, thread extra pieces onto `tx_list`, and mark only the final descriptor with completion interrupt generation.
- `tx_submit()` assigns a cookie and moves the root descriptor to `pending_list`.
- `issue_pending()` starts hardware if the engine is idle by splicing pending work onto `active_list` and copying descriptors into the hardware FIFO.
- IRQ handling marks the engine idle when appropriate, schedules a tasklet, and clears controller IRQ state. The tasklet consumes response entries, completes active descriptors, runs callbacks, and returns descriptors to the free list.

## Dependencies
- Platform device, OF DMA controller registration, IRQ/tasklet APIs.
- DMAengine core and `dma_cookie_*` helpers.
- MMIO polling and standard scatter-gather DMA mapping helpers.

## Integration Points
- Exposes a DT-matchable platform driver for `"altr,socfpga-msgdma"`.
- Registers with `of_dma_controller_register()` using channel-id translation.
- Supports both `DMA_MEMCPY` and `DMA_SLAVE` capability bits.

## Risks
- Descriptor-FIFO writes spin with `mdelay(1)` while the FIFO is full, which can be costly under pressure.
- Completion accounting assumes one response corresponds to one root active descriptor; correctness depends on descriptor chaining semantics remaining aligned.
- Resource cleanup frees the software descriptor array wholesale, so clients must not retain stale async descriptors beyond channel teardown.

## Test/Build Signals
- `CONFIG_ALTERA_MSGDMA` in `drivers/dma/Kconfig` and `drivers/dma/Makefile` controls build inclusion.
- Runtime success is signaled by probe logs, channel registration, DT DMA translation, and interrupt-driven completion.
