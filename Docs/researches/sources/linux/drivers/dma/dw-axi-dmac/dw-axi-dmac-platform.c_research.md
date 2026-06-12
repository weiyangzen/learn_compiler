# Research: sources/linux/drivers/dma/dw-axi-dmac/dw-axi-dmac-platform.c

## Purpose
- Implements the Synopsys DesignWare AXI DMA platform driver, including probe/remove, DMA Engine registration, descriptor construction, interrupt handling, runtime PM, and OF DMA translation.
- Bridges hardware-specific AXI DMAC register programming to the generic `dmaengine` and `virt-dma` frameworks.

## Important APIs/Data Structures
- `struct axi_dma_chip`, `struct dw_axi_dma`, `struct axi_dma_chan`, `struct axi_dma_desc`, and `struct axi_dma_hw_desc` carry device state, channel state, queued descriptors, and hardware LLP entries.
- Descriptor management centers on `axi_desc_alloc()`, `axi_desc_get()`, `axi_desc_put()`, `dw_axi_dma_set_hw_desc()`, and the prep helpers for memcpy, slave SG, and cyclic transfers.
- Channel/device callbacks exported to DMA Engine include `dma_chan_tx_status()`, `dma_chan_issue_pending()`, `dma_chan_terminate_all()`, `dma_chan_pause()`, `dma_chan_resume()`, `dma_chan_alloc_chan_resources()`, and `dw_axi_dma_chan_slave_config()`.
- Probe and runtime entry points include `parse_device_properties()`, `axi_req_irqs()`, `dw_probe()`, `dw_remove()`, `axi_dma_runtime_suspend()`, and `axi_dma_runtime_resume()`.

## Control Flow
- Probe allocates core structures, maps MMIO resources, optionally maps APB registers and resets, parses firmware properties, requests IRQs, initializes channels, and registers the DMA Engine device plus OF DMA controller.
- Transfer submission flows through the DMA Engine prep callbacks, which split requests into LLP-based hardware descriptors, enqueue them via `virt-dma`, and start the first queued descriptor from `dma_chan_issue_pending()`.
- `axi_chan_block_xfer_start()` programs channel configuration, LLP base, interrupt masks, and enable bits, then the hardware runs the list until IRQ completion.
- `dw_axi_dma_interrupt()` disables global interrupts, scans all channel interrupt status registers, dispatches either `axi_chan_handle_err()` or `axi_chan_block_xfer_complete()`, then re-enables interrupts.
- Pause/resume and terminate paths explicitly manipulate channel suspend/enable registers and drain queued `virt-dma` descriptors while keeping runtime PM references balanced.

## Dependencies
- Depends on the DMA Engine core, `virt-dma`, dma pools, runtime PM, OF DMA helpers, reset and clock frameworks, and MMIO helpers including split 64-bit access support.
- Consumes firmware properties such as `dma-channels`, `snps,dma-masters`, `snps,data-width`, `snps,block-size`, `snps,priority`, and optional burst-length restrictions.
- Uses platform IRQ enumeration and device-tree compatible data to select SoC-specific quirks like APB handshake registers or alternate config layouts.

## Integration Points
- Exposes `DMA_MEMCPY`, `DMA_SLAVE`, and `DMA_CYCLIC` operations to DMA clients through `dmaengine`.
- Registers an OF DMA translator via `dw_axi_dma_of_xlate()`, letting device-tree consumers request either a specific hardware handshake mapping or any slave channel.
- Integrates with runtime PM and clock control, so board support and power-management behavior directly affect DMA availability.
- APB-side helpers connect the core AXI DMAC path to Intel KeemBay style handshake and byte/halfword configuration registers.

## Risks
- Descriptor correctness is sensitive to address alignment, width calculation, block splitting, LLP chaining, and the `restrict_axi_burst_len` quirk; mistakes here become data corruption or hard IRQ errors.
- Interrupt handling is channel-scan based and globally masks interrupts during processing, so latency or missed-status bugs can affect all channels.
- Pause/suspend semantics differ across register maps and channel-count modes, making 8-channel versus 16+ channel paths easy to regress.
- Resource accounting mixes runtime PM, dma pools, `virt-dma`, clocks, and optional APB channel locking; leaks or early returns can leave channels wedged.

## Test/Build Signals
- Build success verifies the driver still matches DMA Engine, runtime PM, and firmware-property APIs.
- Runtime observability includes dev_dbg/dev_err logs for non-idle channels, bad descriptors, IRQ status, and probe-time channel counts.
- Good regression targets include memcpy, slave SG, cyclic audio-style traffic, pause/resume, terminate-all, SoC variants with APB registers or reset controls, and DT lookup through `of_dma_controller_register()`.
