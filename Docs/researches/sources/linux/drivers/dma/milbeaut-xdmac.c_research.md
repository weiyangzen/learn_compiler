# Research: sources/linux/drivers/dma/milbeaut-xdmac.c

## Purpose
This file implements the Socionext Milbeaut XDMAC as a dmaengine memcpy provider. It executes one software descriptor at a time per channel, programs register-based source/destination/count state, and completes work from channel interrupts.

## Important APIs/data structures
- `struct milbeaut_xdmac_device`: dmaengine device, MMIO base, and flexible array of channels.
- `struct milbeaut_xdmac_chan`: virt-dma channel with active descriptor pointer and per-channel register base.
- `struct milbeaut_xdmac_desc`: minimal memcpy descriptor containing length, source, destination, and `virt_dma_desc`.
- Core helpers: `milbeaut_xdmac_next_desc()`, `milbeaut_chan_start()`, `milbeaut_xdmac_start()`.
- dmaengine methods: prep memcpy, issue pending, terminate all, synchronize, free resources.

## Control flow
- Probe counts IRQs as channels, allocates the device, maps MMIO, initializes each channel/IRQ pair, globally enables the XDMAC block, registers the dmaengine device, and registers the OF DMA controller.
- `milbeaut_xdmac_prep_memcpy()` allocates a descriptor, stores `len/src/dst`, and returns a virt-dma transaction.
- `milbeaut_xdmac_issue_pending()` starts processing when a queued descriptor exists and no descriptor is active.
- `milbeaut_xdmac_next_desc()` pops the next queued virt descriptor and sets `mc->md`.
- `milbeaut_chan_start()` writes byte count, source, destination, default source/destination burst settings, and then sets the command register bits to enable/start the transfer with interrupts.
- `milbeaut_xdmac_interrupt()` acknowledges the channel interrupt by clearing status bits, completes the current descriptor if present, and immediately starts the next queued transfer.
- `milbeaut_xdmac_terminate_all()` halts the channel, terminates any active descriptor, gathers queued descriptors from virt-dma, and frees them.
- Remove mirrors the HDMAC pattern: terminate each channel synchronously, free resources, unregister OF and dmaengine state, then globally disable the block.

## Dependencies
- Linux dmaengine and virt-dma.
- Device tree simple DMA xlate, one IRQ per channel, and one MMIO resource.
- No clock handling appears in this file; the block is simply enabled through a register bit.

## Integration points
- Matches `"socionext,milbeaut-m10v-xdmac"`.
- Registers `DMA_MEMCPY` capability with bus widths 1, 2, 4, and 8 bytes.
- Uses `of_dma_simple_xlate`, so channels are exposed as standard indexed OF DMA channels without custom argument handling.

## Risks
- The driver is strictly register-programmed and single-descriptor active per channel; there is no hardware descriptor chaining, so IRQ rate can be high for many small copies.
- There is no explicit residue computation beyond cookie status, so clients only get completion-level tracking.
- Teardown has the same termination risk as HDMAC: failing `dmaengine_terminate_sync()` can leak resources or leave hardware active.
- Global enable/disable is coarse-grained; if future hardware variants require clock or reset sequencing, this driver would need expansion.

## Test/build signals
- Positive runtime signals are successful channel IRQ requests, no synchronous terminate failures on remove, and memcpy operations completing through cookie status.
- Useful tests include back-to-back queued memcpy operations, multi-channel concurrent use, and teardown under load.
