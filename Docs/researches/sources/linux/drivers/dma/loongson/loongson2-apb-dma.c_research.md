# Research: sources/linux/drivers/dma/loongson/loongson2-apb-dma.c

## Purpose
`loongson2-apb-dma.c` implements the single-channel Loongson-2 APB DMA controller. It prepares linked hardware descriptors for slave SG and cyclic transfers, runs them through a `virt-dma` queue, and exposes the controller through device tree.

## Important APIs/Data Structures
- Core objects: `struct ls2x_dma_priv`, `struct ls2x_dma_chan`, `struct ls2x_dma_desc`, `struct ls2x_dma_sg`, and `struct ls2x_dma_hw_desc`.
- Descriptor helpers: `ls2x_dmac_detect_burst()`, `ls2x_dma_fill_desc()`, and `ls2x_dma_start_transfer()`.
- DMAengine hooks: `ls2x_dma_prep_slave_sg()`, `ls2x_dma_prep_dma_cyclic()`, `ls2x_dma_issue_pending()`, `ls2x_dma_pause()`, `ls2x_dma_resume()`, `ls2x_dma_terminate_all()`, and `ls2x_dma_synchronize()`.
- Lifecycle: `ls2x_dma_alloc_chan_resources()`, `ls2x_dma_free_chan_resources()`, `ls2x_dma_chan_init()`, and `ls2x_dma_probe()`.

## Control Flow
- Probe allocates the private object, maps registers, enables the clock, initializes the single `virt-dma` channel plus IRQ, fills the DMAengine capability table, registers the DMAengine device, and registers an OF DMA controller by channel ID.
- Resource allocation creates a DMA pool from which each SG element or period obtains a hardware descriptor.
- Prep for SG transfers copies bus direction, peripheral address, transfer length, and linked-list pointers into one hardware descriptor per SG segment.
- Cyclic prep creates one descriptor per period and closes the last descriptor back to the first, marking the software descriptor as cyclic.
- `issue_pending()` starts the next queued descriptor only when no active descriptor is already attached to the channel.
- The IRQ handler either emits cyclic callbacks or completes one-shot descriptors, then immediately starts the next queued transfer; if the queue empties, it writes a stop command.

## Dependencies
- Uses DMAengine, `virt-dma`, DMA pools, OF DMA registration, platform IRQs, optional clocks, and 64-bit MMIO helper access.
- Requires caller-supplied `dma_slave_config` to determine addresses, direction, and effective burst sizing.

## Integration Points
- Advertises `DMA_SLAVE` and `DMA_CYCLIC`.
- OF clients obtain the single exposed channel through `of_dma_xlate_by_chan_id`.
- The driver is tightly coupled to APB peripheral FIFO transfers rather than mem-to-mem usage, matching the Kconfig help text.

## Risks
- Burst-size detection rejects obviously invalid configurations but otherwise derives segment sizing from bus width and `maxburst`; bad client config can still produce surprising transfer chunking.
- Descriptor ownership is manual and single-channel, so logic assumes no concurrent hardware context beyond the one active descriptor pointer.
- The file calls `dmaenginem_async_device_register()`, which stands out as an unusual symbol spelling and is a build-risk if the intended helper is not provided by local headers/macros.

## Test/Build Signals
- No self-tests are embedded; validation is via successful probe, IRQ-driven completions, and correct cyclic callback behavior.
- Build success depends on the registration helper name resolving and on `virt-dma` integration compiling cleanly.
- Runtime diagnostics include probe errors for clock/MMIO/IRQ failures and logs on registration success.
