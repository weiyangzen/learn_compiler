# Research: sources/linux/include/linux/shdma-base.h

## Purpose
`shdma-base.h` defines the shared base library interface for SH-based DMA engine controllers. It provides embedded base objects for devices, channels, descriptors, and slaves, plus the hardware operation callbacks used by concrete DMA controller drivers.

## Important APIs/data structures
- `enum shdma_pm_state` tracks channel power-management/transfer state: established, busy, or pending.
- `struct shdma_slave` stores a slave ID.
- `struct shdma_desc` embeds a DMA async transaction descriptor, list node, direction, partial-progress tracking, cookie, chunk count, mark, and cyclic flag.
- `struct shdma_chan` embeds a generic `dma_chan`, channel lock, descriptor queues, channel metadata, IRQ, slave IDs, hardware request line, and PM state.
- `struct shdma_ops` is the controller operation table for descriptor completion checks, halt/busy checks, slave address lookup, descriptor setup, slave binding, transfer setup/start, embedded descriptor lookup, IRQ processing, and partial progress.
- `struct shdma_dev` embeds `struct dma_device`, channel pointers, operation table, and descriptor size.
- APIs include IRQ request, reset, channel probe/remove, device init/cleanup, and optional `shdma_chan_filter()`.

## Control flow
A concrete controller embeds these base structures, initializes `shdma_dev` with `shdma_ops`, calls `shdma_init()`, probes channels with `shdma_chan_probe()`, and exposes DMA engine channels. Transfer preparation fills `shdma_desc`; setup and start dispatch through `shdma_ops`. IRQ handling calls the controller callback to determine completion and then advances DMA engine state. Cleanup removes channels and device resources.

## Dependencies
The header includes DMA engine, interrupt, list, and type definitions. `shdma_chan_filter()` is real only when `CONFIG_SH_DMAE_BASE` is enabled; otherwise it returns false.

## Integration points
It integrates SH DMA controller drivers with the generic DMA engine framework. `sh_dma.h` builds on it for platform-specific DMAC data, while DMA clients interact through standard `dma_chan` and `dma_async_tx_descriptor` interfaces.

## Risks
Many `shdma_ops` callbacks are documented as atomic, so implementations must avoid sleeping. Descriptor queues are protected by `chan_lock`; incorrect locking can corrupt active or free descriptors. PM states distinguish transfer preparation from established operation, so state transitions are important for suspend/resume and pending transfers. The `shdma_for_each_chan` macro assumes the channel pointer array is indexed for `dma_dev.chancnt`.

## Test/build signals
Build signals include `CONFIG_SH_DMAE_BASE` and concrete SH DMA drivers. Runtime signals include channel allocation/filtering, descriptor setup for slave and cyclic transfers, IRQ completion, partial progress reporting, reset behavior, suspend/resume interactions, and cleanup with outstanding/free descriptors.
