# Research: sources/linux/drivers/dma/moxart-dma.c

## Purpose
This driver implements the MOXART APB DMA engine as a slave DMA provider. It supports up to four hardware channels, each processing one queued virt-dma descriptor made of an SG list and advancing SG entries one interrupt at a time.

## Important APIs/data structures
- `struct moxart_dmadev`: top-level dmaengine device plus four fixed slave channels and one shared IRQ.
- `struct moxart_chan`: virt-dma channel with MMIO base, active descriptor, cached slave config, allocation/error state, request-line number, and current SG index.
- `struct moxart_desc`: flexible-array descriptor storing direction, device address, SG count, transfer width encoding, and copied SG entries.
- `struct moxart_sg`: per-segment address and length pair.
- Key functions: `moxart_slave_config`, `moxart_prep_slave_sg`, `moxart_issue_pending`, `moxart_dma_start_desc`, `moxart_dma_interrupt`, `moxart_tx_status`, `moxart_terminate_all`.

## Control flow
- Probe allocates the controller object, parses one shared IRQ, maps MMIO, initializes the slave dmaengine device and four fixed channels, requests the IRQ, registers the async device, and registers OF DMA translation.
- `moxart_of_xlate()` grabs any free slave channel and stores the DMA spec argument as `line_reqno`, which later becomes the hardware request line selection.
- `moxart_alloc_chan_resources()` simply marks the channel allocated.
- `moxart_slave_config()` caches the slave config and programs the channel control register: burst mode, transfer width, source/destination increment mode, AHB/APB side selection, and the request line bits based on direction.
- `moxart_prep_slave_sg()` validates slave direction, derives the element-size encoding from the configured bus width, allocates a descriptor with copied SG metadata, and returns a virt-dma transaction.
- `moxart_issue_pending()` starts the next queued descriptor if the channel is idle.
- `moxart_dma_start_desc()` pops the next virt-dma descriptor, resets SG index, and starts the first SG entry. `moxart_dma_start_sg()` writes source/destination addresses, computes DMA cycles from length and element size, and enables the hardware.
- The shared IRQ handler iterates all four channels, checking each allocated channel’s control register. Completion interrupts either advance to the next SG entry or complete the descriptor and launch the next queued descriptor. Error interrupts latch `ch->error`.
- `moxart_tx_status()` reports residue from either a queued descriptor or the in-flight descriptor by combining remaining SG lengths and hardware cycles.
- `moxart_terminate_all()` stops the hardware, clears interrupt enables, drops the active descriptor, drains queued descriptors from virt-dma, and frees them.

## Dependencies
- Linux dmaengine and virt-dma.
- OF DMA and a single IRQ for the whole controller.
- APB/AHB-specific control semantics hard-coded in register fields and transfer-width tables.

## Integration points
- Matches `"moxa,moxart-dma"`.
- Registers `DMA_SLAVE` and `DMA_PRIVATE`.
- OF clients obtain channels through `moxart_of_xlate()` and specify one DMA argument for the hardware request line.
- Supports slave directions only, using the cached `dma_slave_config` to determine device address and width.

## Risks
- Channel allocation is simplistic: `dma_get_any_slave_channel()` plus a per-channel `allocated` flag means request ordering can affect channel choice and request-line assignment.
- Error handling is sticky but shallow; `ch->error` only changes `tx_status()` results and there is no stronger recovery beyond terminate/restart.
- Residue calculation depends on cycle countdown and the `es_bytes` table; any mismatch between cycle semantics and transfer width interpretation would skew results.
- The code assumes the control register both reports and clears interrupt status bits directly, which is hardware-specific and can be fragile.

## Test/build signals
- Positive runtime signals are shared IRQ registration, OF DMA controller registration, and descriptors advancing across multi-entry SG lists.
- Good tests include all supported bus widths, request-line mapping from DT, error-path propagation to `DMA_ERROR`, and residue checks on partially completed transfers.
