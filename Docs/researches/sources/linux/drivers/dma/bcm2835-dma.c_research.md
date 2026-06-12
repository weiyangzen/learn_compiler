# Research: sources/linux/drivers/dma/bcm2835-dma.c

## Purpose
This file implements the BCM2835 DMA controller as a DMAEngine provider for Raspberry Pi-class Broadcom SoCs. It supports slave SG transfers, cyclic audio-style transfers, and memory-to-memory memcpy using hardware control blocks.

## Important APIs/data structures
- `struct bcm2835_dmadev`: top-level controller containing the DMAEngine device, MMIO base, and a mapped zero page used to optimize silent transmit buffers.
- `struct bcm2835_chan`: per-channel state built on `virt_dma_chan`, holding config, DREQ selection, IRQ details, channel registers, and the active descriptor.
- `struct bcm2835_desc`: DMA descriptor containing direction, cyclic flag, aggregate size, and a flex-array of control block entries.
- `struct bcm2835_dma_cb`: hardware control block format written to DMA-coherent pool memory.
- `bcm2835_dma_create_cb_chain()`: allocates and links the hardware CB chain for memcpy, SG, and cyclic operations.
- `bcm2835_dma_callback()`: IRQ handler that clears interrupt state, services cyclic callbacks, and completes non-cyclic descriptors.

## Control flow
- `bcm2835_dma_probe()` configures a 32-bit DMA mask, maps controller registers, populates DMAEngine capabilities and callbacks, maps a zero page for TX-zero optimization, reads the DT channel mask, resolves per-channel IRQs, initializes each usable channel, registers the OF DMA controller, then registers the DMAEngine device.
- `bcm2835_dma_chan_init()` allocates per-channel software state, initializes `virt-dma`, binds channel base/IRQ info, and detects whether the hardware channel is a LITE channel by reading the debug register.
- `bcm2835_dma_alloc_chan_resources()` creates a DMA pool for aligned control blocks and requests the channel IRQ.
- Prep callbacks create descriptor chains:
  - `bcm2835_dma_prep_dma_memcpy()` splits a memcpy into as many CBs as required by the normal/LITE max transfer size.
  - `bcm2835_dma_prep_slave_sg()` counts SG frames, allocates a chain, and populates source/destination addresses from scatterlist entries.
  - `bcm2835_dma_prep_dma_cyclic()` builds a looping CB ring, optionally marking period boundaries with interrupts.
- `bcm2835_dma_issue_pending()` starts the next queued `virt-dma` descriptor if the channel is idle.
- `bcm2835_dma_start_desc()` writes the first CB address to the hardware and sets `ACTIVE`.
- `bcm2835_dma_callback()` acknowledges the interrupt; cyclic descriptors call `vchan_cyclic_callback()`, while non-cyclic descriptors are completed once the current CB address register drops to zero.
- `bcm2835_dma_terminate_all()` aborts the current transfer, reclaims queued descriptors, and frees them through `virt-dma`.

## Dependencies
- DMAEngine core and `virt-dma`.
- DMA pools for control block allocation.
- OF DMA controller registration and OF translation for DREQ selection.
- MMIO register access, IRQ handling, and system PM late suspend hooks.

## Integration points
- Platform driver `bcm2835-dma` matches `brcm,bcm2835-dma`.
- OF DMA translation `bcm2835_dma_xlate()` returns a slave channel and stores the DT DREQ argument into the channel.
- Exposes `DMA_SLAVE`, `DMA_PRIVATE`, `DMA_CYCLIC`, and `DMA_MEMCPY`.
- Uses standard `dma_slave_config` source/destination addresses and only supports 4-byte slave bus widths.
- Suspend-late integration rejects system suspend if any channel still has a nonzero current CB address.

## Risks
- Shared IRQ handling depends on reading the channel interrupt bit correctly; bad DT IRQ wiring can cause lost completions or spurious sharing.
- LITE channels have a smaller maximum frame length, so incorrect splitting would truncate long transfers.
- Residue reporting for the running descriptor depends on current source/destination pointer reads and is approximate to burst granularity.
- Cyclic prep warns but still allows buffer lengths not divisible by period length, which can produce irregular interrupt cadence.
- `bcm2835_dma_abort()` waits for outstanding writes with a bounded timeout; peripherals that never return AXI responses can leave the driver reporting timeout errors.

## Test/build signals
- Built as a module platform driver with late suspend PM hooks.
- Probe logs DT issues such as missing `brcm,dma-channel-mask` or legacy IRQ naming, which are concrete bring-up signals.
- The driver sets `descriptor_reuse = true` and `DMA_RESIDUE_GRANULARITY_BURST`, indicating expected DMAEngine behavior to validate in clients.
- Runtime debug messages announce channel allocation/free and controller load.
