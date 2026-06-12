# Research: sources/linux/drivers/mailbox/bcm-pdc-mailbox.c

## Purpose
This driver exposes Broadcom PDC/FA2 DMA rings as a mailbox controller for SPU offload engines. It builds TX and RX DMA descriptor rings from `brcm_message` scatterlists, tracks paired request/response descriptors, and reports completed responses to mailbox clients.

## Important APIs/Data Structures
- `struct pdc_state` is the central state object: platform device, mailbox controller, IRQ work item, mapped PDC registers, DMA pools, TX/RX rings, descriptor indices, response contexts, statistics, and hardware mode.
- `struct dma64dd`, `struct dma64_regs`, and `struct pdc_regs` model the DMA descriptor and register layout.
- `struct pdc_rx_ctx` tracks receive-side context, destination scatterlist, descriptor count, and response metadata buffer for a frame.
- `pdc_mbox_chan_ops` implements send, polling last-tx-done, startup, and shutdown.
- OF match data distinguishes `brcm,iproc-pdc-mbox` from `brcm,iproc-fa2-mbox`.

## Control Flow
Probe allocates `pdc_state`, sets a 39-bit DMA mask, creates a DMA pool for rings, reads device tree properties such as `brcm,rx-status-len` and `brcm,use-bcm-hdr`, maps registers, creates an RX metadata buffer pool, initializes hardware registers, initializes deferred work, requests the interrupt, registers a one-channel mailbox controller, and creates debugfs stats. Startup allocates and programs TX/RX rings for ringset 0. Send accepts only `BRCM_MESSAGE_SPU`, DMA maps source and destination scatterlists, verifies ring space, posts RX descriptors to catch the response, posts TX descriptors for the request, and advances DMA pointers. The hard IRQ masks and clears PDC interrupt status, then queues bottom-half work. The work callback processes complete RX frames, unmaps matching TX/RX scatterlists, returns `brcm_message` completion data to the client, and reenables interrupts. Shutdown frees rings, while remove disables hardware, cancels work, and destroys pools.

## Dependencies
The driver depends on DMA pools and coherent DMA masks, scatterlist DMA mapping, platform MMIO, OF IRQ parsing, mailbox controller APIs, Broadcom mailbox message definitions, debugfs, and workqueue deferred handling.

## Integration Points
The driver registers one mailbox channel per PDC instance and relies on mailbox polling (`last_tx_done`) to throttle submissions based on available ring descriptors. Mailbox clients pass `struct brcm_message` with SPU source/destination scatterlists and an opaque context; the same context is returned on completion.

## Risks
Ring accounting is the major risk: TX and RX descriptor counts, frame start indices, and response metadata must remain paired or completions will unmap the wrong scatterlists. Error paths in `pdc_send_data()` can return after DMA mapping without unmapping in every ring-full case. Interrupt masking depends on the work callback always running to reenable interrupts, and a stalled workqueue would leave the device masked.

## Test/Build Signals
The first build signal is whether this exact source compiles, especially near the duplicated `pdc_ring_init()` signature. Runtime tests should cover probe for both PDC and FA2 compatibles, ring allocation/startup, SPU request submission with multi-entry and oversized scatterlist buffers, ring-full throttling, IRQ-to-work completion, DMA unmapping, debugfs stats, and remove cleanup.
