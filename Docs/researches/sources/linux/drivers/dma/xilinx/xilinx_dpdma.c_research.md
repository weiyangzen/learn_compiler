# Research: sources/linux/drivers/dma/xilinx/xilinx_dpdma.c

## Purpose
- Implements the Xilinx ZynqMP DisplayPort DMA (DPDMA) engine as a DMAEngine provider specialized for memory-to-display traffic.
- Manages six hardware channels, descriptor scheduling around VSYNC, grouped video-channel triggering, error recovery, and a small debugfs surface for test injection.

## Important APIs/Data Structures
- `struct xilinx_dpdma_device` owns the DMAEngine device, mapped registers, clock, IRQ, channel array, and the `ext_addr` flag for 48-bit addressing.
- `struct xilinx_dpdma_chan` is the per-channel state object containing a `virt_dma_chan`, local lock, wait queue for stop synchronization, descriptor pool, running/group flags, pending/active transaction pointers, and an error tasklet.
- `struct xilinx_dpdma_tx_desc` is the virtual DMA transaction wrapper; it owns a list of `struct xilinx_dpdma_sw_desc` objects and an `error` retry marker.
- `struct xilinx_dpdma_hw_desc` is the hardware descriptor ABI consumed by the DPDMA block, including transfer geometry, source page addresses, next pointer, and control bits.
- DMAEngine callbacks include `xilinx_dpdma_prep_dma_cyclic()`, `xilinx_dpdma_prep_interleaved_dma()`, `xilinx_dpdma_alloc_chan_resources()`, `xilinx_dpdma_issue_pending()`, `xilinx_dpdma_config()`, `xilinx_dpdma_pause()`, `xilinx_dpdma_resume()`, `xilinx_dpdma_terminate_all()`, and `xilinx_dpdma_synchronize()`.
- Internal scheduling and recovery pivots around `xilinx_dpdma_chan_queue_transfer()`, `xilinx_dpdma_chan_vsync_irq()`, `xilinx_dpdma_chan_done_irq()`, `xilinx_dpdma_chan_stop()`, `xilinx_dpdma_handle_err_irq()`, and `xilinx_dpdma_chan_err_task()`.

## Control Flow
- Probe enters `xilinx_dpdma_probe()`: allocate the device object, fetch the AXI clock, map registers, reset hardware state with `dpdma_hw_init()`, request the shared IRQ, initialize six channel objects, populate DMAEngine capability callbacks, register the DMA device, and register the OF DMA translator.
- Each channel is initialized by `xilinx_dpdma_chan_init()`, which wires up `virt-dma`, the per-channel lock, stop waitqueue, descriptor free callback, and error tasklet.
- Descriptor preparation supports only `DMA_MEM_TO_DEV`. Cyclic mode builds one software descriptor per period in `xilinx_dpdma_chan_prep_cyclic()`, while interleaved mode creates a single descriptor from the DMA template in `xilinx_dpdma_chan_prep_interleaved_dma()`. Both routes allocate hardware descriptors from a DMA pool and fill address-extension fields when needed.
- Prepared transfers are submitted through `virt-dma`; `xilinx_dpdma_issue_pending()` then calls `xilinx_dpdma_chan_queue_transfer()` under both channel and `vchan` locks. That function promotes the next virtual descriptor to `desc.pending`, assigns `desc_id` values from the DMA cookie, writes the descriptor start address into hardware, enables and unpauses the channel if this is the first frame, and triggers either a single channel or a synchronized video-group trigger via the global trigger register.
- Completion is two-stage. `xilinx_dpdma_chan_done_irq()` reacts to DESC_DONE by firing cyclic callbacks on the current active descriptor, while `xilinx_dpdma_chan_vsync_irq()` uses the hardware `DESC_ID` at VSYNC to decide whether the pending descriptor replaced the active one. When it did, the old active descriptor is cookie-completed, the pending descriptor becomes active, and the next queued transfer is scheduled.
- Stop/termination is asynchronous. `xilinx_dpdma_terminate_all()` pauses the channel or the whole grouped video set, drains virtual queued descriptors, and leaves active/pending descriptors to be cleaned up later. `xilinx_dpdma_synchronize()` calls `xilinx_dpdma_chan_stop()`, waits for “no outstanding” status, terminates pending/active vdescs, and synchronizes callbacks.
- IRQ handling in `xilinx_dpdma_irq_handler()` acknowledges status and error registers, fans out VSYNC to all channels, dispatches DONE and NO_OSTAND events per bitmask, and routes channel/global errors to `xilinx_dpdma_handle_err_irq()`.
- Error processing disables relevant interrupts, schedules per-channel tasklets, waits for outstanding transactions to drain, disables the channel, dumps descriptor state, optionally resubmits the failed active descriptor, reenables error interrupts, and restarts scheduling.

## Dependencies
- Depends on DMAEngine core plus `virt-dma`.
- Uses DMA pools, tasklets, wait queues, debugfs, platform/OF DMA helpers, and clock APIs.
- Consumes the DT binding header `dt-bindings/dma/xlnx-zynqmp-dpdma.h` for channel IDs and expects channel IDs in OF DMA specifiers.
- Uses a custom `struct xilinx_dpdma_peripheral_config` passed through `dma_slave_config.peripheral_config` to mark video-group participation.

## Integration Points
- Registers slave DMA channels through `of_dma_xilinx_xlate()`, allowing DisplayPort-related clients to request a specific DPDMA channel ID.
- Integrates with `virt-dma` cookie management and callback handling rather than hand-rolling descriptor queues.
- Couples tightly to display timing: VSYNC drives active/pending descriptor promotion, and grouped video channels must all reach ready state before the global trigger is asserted.
- Debugfs hooks provide limited runtime observability and interrupt-test injection for descriptor-done paths.

## Risks
- The descriptor lifetime model is unusual: DONE IRQs only trigger callbacks, while actual descriptor completion is deferred until VSYNC confirms hardware switched descriptors. Any race in DESC_ID matching can create duplicate callbacks or stalled promotion.
- Grouped video-channel behavior depends on synchronized readiness across VIDEO0-2; a single lagging channel blocks triggering for the group.
- Stop and error paths rely on “no outstanding” interrupts or polling windows up to 50 ms; timing issues can leave channels paused but not safely disabled.
- The driver supports only memory-to-device traffic, and interleaved mode requires repeat plus load-at-EOT flags; clients using generic DMAEngine patterns may get silent `NULL` prep failures.
- Descriptor alignment and line-size constraints are strict; misconfigured clients hit runtime failures rather than compile-time validation.

## Test/Build Signals
- Build signals: compilation against `virt-dma`, debugfs, and the xilinx DPDMA DMAEngine interfaces.
- Runtime signals include channel-specific `dev_err`/`dev_dbg` output for alignment failures, outstanding-transaction timeouts, VSYNC race retries, and descriptor dumps after errors.
- Valuable tests include cyclic framebuffer-style transfers, interleaved video descriptors with video-group triggering, stop/synchronize behavior while traffic is active, and error-injection paths that exercise the tasklet recovery logic.
