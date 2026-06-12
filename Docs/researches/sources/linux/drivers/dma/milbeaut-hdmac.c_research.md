# Research: sources/linux/drivers/dma/milbeaut-hdmac.c

## Purpose
This driver implements the Socionext Milbeaut HDMAC as a slave DMA engine. It executes scatter/gather transfers one segment at a time per channel, programming hardware registers for each SG element and advancing through the list on interrupts.

## Important APIs/data structures
- `struct milbeaut_hdmac_device`: dmaengine device, clock, register base, and flexible array of channels.
- `struct milbeaut_hdmac_chan`: virt-dma channel state with current active descriptor, MMIO channel base, slave ID, and cached `dma_slave_config`.
- `struct milbeaut_hdmac_desc`: descriptor holding a private SG copy, current SG index, transfer direction, and `virt_dma_desc`.
- Register programming helpers are embedded in `milbeaut_chan_start()`.
- dmaengine entry points include `milbeaut_hdmac_chan_config`, `milbeaut_hdmac_prep_slave_sg`, `milbeaut_hdmac_issue_pending`, `milbeaut_hdmac_tx_status`, `milbeaut_hdmac_terminate_all`, pause/resume, and synchronize.

## Control flow
- Probe counts IRQs to size the channel array, sets a 32-bit DMA mask, maps MMIO, enables the clock, initializes each channel with an IRQ and virt-dma state, registers the dmaengine device, and registers an OF DMA controller translator.
- `milbeaut_hdmac_prep_slave_sg()` accepts only slave directions, allocates a descriptor, deep-copies the SG array, stores the direction, and returns a virt-dma transaction.
- `milbeaut_hdmac_issue_pending()` starts work when the virt-dma queue is non-empty and no descriptor is active.
- `milbeaut_hdmac_next_desc()` pops the next virt descriptor from the queue and installs it as `mc->md`.
- `milbeaut_chan_start()` programs the current SG element: chooses source/destination addresses based on direction, derives width and burst parameters from `dma_slave_config`, programs global enable, source/dest addresses, control bits, transfer count, and finally sets the enable bit in the per-channel register.
- `milbeaut_hdmac_interrupt()` acknowledges and disables the interrupt bits, advances `sg_cur`, completes the descriptor if the SG list is exhausted, otherwise starts the next SG element immediately.
- `milbeaut_hdmac_tx_status()` computes residue from both the in-flight SG element and remaining queued SG entries.
- `milbeaut_hdmac_terminate_all()` disables the channel, terminates the active descriptor if present, drains queued descriptors from virt-dma, and frees them.
- Remove iterates all registered channels, uses `dmaengine_terminate_sync()` to stop any active work, frees channel resources again to prevent leaks, then unregisters OF and dmaengine state and disables the clock.

## Dependencies
- Linux dmaengine and virt-dma.
- Device tree DMA controller registration and one IRQ per hardware channel.
- A device clock and 32-bit DMA addressing.
- Uses `FIELD_PREP()` and register bit macros heavily for hardware formatting.

## Integration points
- Matches `"socionext,milbeaut-m10v-hdmac"`.
- Registers DMA capabilities `DMA_SLAVE` and `DMA_PRIVATE`.
- Supports `DMA_MEM_TO_DEV` and `DMA_DEV_TO_MEM` with bus widths of 1, 2, or 4 bytes.
- OF clients request a channel and pass one DMA spec argument, which becomes the channel `slave_id`.

## Risks
- SG lists are copied into private memory, so prep cost scales with SG length and failures can occur under memory pressure.
- Completion and residue accounting depend on current hardware address registers; mismatches between programmed width/burst and actual peripheral behavior would skew residue.
- Remove explicitly warns that failing `dmaengine_terminate_sync()` can cause resource leakage or use-after-free because device memory may still be active during teardown.
- The driver runs only one descriptor at a time per channel and advances SG entries in IRQ context, which can limit throughput relative to hardware-linked descriptors.

## Test/build signals
- Runtime success requires clock enable, IRQ registration per channel, and OF DMA controller registration.
- Positive functional signals are correct multi-segment SG progression and accurate residue for active transfers.
- Teardown behavior is a key test target because the remove path assumes `terminate_sync()` succeeds.
