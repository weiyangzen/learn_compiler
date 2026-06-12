# Research: sources/linux/drivers/dma/xilinx/xilinx_dma.c

## Purpose
- Implements a multi-IP Xilinx DMA engine driver that covers AXI DMA, AXI VDMA, AXI CDMA, and AXI MCDMA behind one platform driver.
- Bridges those hardware blocks into Linux DMAEngine by handling channel discovery, descriptor allocation, transfer preparation, interrupt completion, and device-tree based registration.

## Important APIs/Data Structures
- `struct xilinx_dma_device` is the per-controller container holding mapped registers, clocks, DMAEngine registration state, per-channel pointers, transfer limits, and IP-type specific configuration.
- `struct xilinx_dma_chan` is the per-channel runtime object with pending/active/done descriptor lists, segment pools, IRQ/tasklet state, direction, SG/cyclic flags, and function pointers for `start_transfer` and `stop_transfer`.
- `struct xilinx_dma_tx_descriptor` wraps one DMAEngine transaction and owns a list of hardware-facing segment objects plus completion/error bookkeeping.
- Hardware descriptor layouts are specialized per IP: `struct xilinx_axidma_desc_hw`, `struct xilinx_vdma_desc_hw`, `struct xilinx_cdma_desc_hw`, and `struct xilinx_aximcdma_desc_hw`.
- Key DMAEngine entry points are `xilinx_dma_alloc_chan_resources()`, `xilinx_dma_tx_submit()`, `xilinx_dma_issue_pending()`, `xilinx_dma_tx_status()`, `xilinx_dma_terminate_all()`, `xilinx_dma_synchronize()`, and the prep helpers such as `xilinx_dma_prep_slave_sg()`, `xilinx_dma_prep_dma_cyclic()`, `xilinx_cdma_prep_memcpy()`, and `xilinx_vdma_dma_prep_interleaved()`.
- Probe-time configuration is driven by `struct xilinx_dma_config`, which selects clock init, IRQ handler, maximum channel count, and the IP subtype.

## Control Flow
- Probe starts in `xilinx_dma_probe()`: identify the compatible IP type, enable clocks, map registers, parse DT properties such as address width and SG length width, populate DMAEngine capability callbacks, probe child channel nodes, then register both the DMAEngine device and the OF DMA controller.
- Each child node is processed by `xilinx_dma_child_probe()` and `xilinx_dma_chan_probe()`, which infer direction from the child compatible string, assign register offsets, request IRQs, bind the correct start/stop functions, detect SG support, reset the hardware channel, and publish the channel to DMAEngine.
- Descriptor preparation is IP-specific. AXI DMA and MCDMA split SG entries or vectors into descriptor chains, AXI DMA cyclic mode closes the chain into a ring, CDMA builds memcpy descriptors, and VDMA encodes 2D/interleaved frame parameters.
- Submission uses `xilinx_dma_tx_submit()`, which assigns a cookie, appends the descriptor to `pending_list` through `append_desc_queue()`, marks cyclic state when needed, and leaves execution to `xilinx_dma_issue_pending()`.
- `xilinx_dma_issue_pending()` acquires the channel lock and calls the IP-specific `start_transfer()` callback. Those callbacks program current/tail descriptor pointers or direct-mode registers, update interrupt coalescing, start the engine, move descriptors from `pending_list` to `active_list`, and clear `idle`.
- IRQ handling splits between `xilinx_dma_irq_handler()` for AXI DMA/VDMA/CDMA and `xilinx_mcdma_irq_handler()` for MCDMA. The handlers acknowledge status bits, flag unrecoverable errors, mark completed descriptors via `xilinx_dma_complete_descriptor()`, restart the next queued transfer if the channel became idle, and schedule the cleanup tasklet.
- Deferred completion runs in `xilinx_dma_do_tasklet()` via `xilinx_dma_chan_desc_cleanup()`, which finalizes cookies, invokes callbacks, frees descriptor storage, and maintains cyclic descriptor reuse.
- Reset/terminate flow goes through `xilinx_dma_chan_reset()`, `xilinx_dma_reset()`, `xilinx_dma_terminate_all()`, and `xilinx_dma_synchronize()`, which stop hardware, reclaim lists, and clear channel error state.

## Dependencies
- Depends on Linux DMAEngine core APIs and internal `dmaengine.h`.
- Uses DMA-coherent memory allocation, DMA pools, tasklets, IRQ handling, OF DMA helpers, and clock framework APIs.
- Consumes DT properties such as `xlnx,sg-length-width`, `xlnx,addrwidth`, `xlnx,num-fstores`, `xlnx,flush-fsync`, `xlnx,datawidth`, `xlnx,include-dre`, `xlnx,irq-delay`, and AXI stream connectivity flags.
- Uses 64-bit MMIO helpers (`io-64-nonatomic-lo-hi`) when the IP supports extended addressing.

## Integration Points
- Registers a DMAEngine provider whose capabilities vary by IP subtype: slave SG, cyclic, interleaved video, memcpy, and peripheral DMA vectors.
- Publishes OF DMA translation through `of_dma_xilinx_xlate()`, so DT clients request specific channel indices from the DMA controller.
- Exposes engine metadata support when AXI DMA is connected to an AXI Stream endpoint through `xilinx_dma_metadata_ops`.
- Integrates with per-channel IRQs, board clock topology, and child-node compatible strings, so DT description is part of the runtime contract.

## Risks
- The file multiplexes four related but different IP families, so regressions in shared list management, residue calculation, or reset logic can affect only one subtype and be easy to miss.
- Completion semantics differ across simple mode, SG mode, cyclic mode, VDMA frame-store mode, and MCDMA per-TDEST operation; stale assumptions in common paths can corrupt descriptor lifetime.
- Error recovery is partial for flush-on-fsync VDMA cases, but other error paths mark the channel unusable until reset; failed reset effectively wedges the channel.
- Descriptor chaining is manually patched in software (`next_desc` rewriting in `append_desc_queue()` and prep helpers), so off-by-one or mixed segment-type bugs would surface as hardware stalls or memory corruption.
- Probe depends heavily on DT correctness for channel type, widths, IRQ numbering, and frame-store counts.

## Test/Build Signals
- Build signals: this file must compile against DMAEngine, OF DMA, clock, and IO helper APIs for all enabled Xilinx DMA configurations.
- Runtime signals include probe banners for AXI DMA/CDMA/VDMA/MCDMA, error logs from IRQ handlers, and debug traces around SG enablement or pending-count saturation.
- Useful regression coverage includes AXI DMA slave SG and cyclic audio/video workloads, CDMA memcpy, VDMA interleaved frame transfers, MCDMA multi-channel TDEST routing, error injection, and DT-based client channel lookup.
