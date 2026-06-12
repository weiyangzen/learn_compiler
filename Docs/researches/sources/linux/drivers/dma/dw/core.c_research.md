# Research: sources/linux/drivers/dma/dw/core.c

## Purpose
- Implements the shared DMA Engine core for Synopsys DesignWare AHB DMA controllers, including descriptor pooling, queueing, interrupt handling, channel configuration, and generic probe/remove logic.
- Serves as the central runtime layer used by both the platform and PCI front-ends, with backend-specific behavior supplied through function pointers installed by `dw.c` or `idma32.c`.

## Important APIs/Data Structures
- Descriptor lifecycle is managed through `dwc_desc_get()`, `dwc_desc_put()`, `dwc_tx_submit()`, and the `struct dw_desc` lists hanging off each `struct dw_dma_chan`.
- Transfer execution and completion paths revolve around `dwc_dostart()`, `dwc_do_single_block()`, `dwc_scan_descriptors()`, `dwc_complete_all()`, and `dw_dma_tasklet()`.
- Channel/device callbacks exported to DMA Engine include `dwc_config()`, `dwc_pause()`, `dwc_resume()`, `dwc_terminate_all()`, `dwc_issue_pending()`, `dwc_alloc_chan_resources()`, `dwc_free_chan_resources()`, and `dwc_caps()`.
- Probe and power helpers include `do_dma_probe()`, `do_dma_remove()`, `do_dw_dma_on()`, `do_dw_dma_off()`, `do_dw_dma_enable()`, and `do_dw_dma_disable()`.

## Control Flow
- `do_dma_probe()` maps the platform-provided hardware parameters into a `struct dw_dma`, initializes channel state and callbacks, creates a descriptor pool, requests the IRQ, and registers the DMA Engine device.
- DMA submissions enter through prep helpers in other files, then `dwc_tx_submit()` attaches descriptors to the software queue; `dwc_issue_pending()` starts the first queued descriptor when the channel is idle.
- `dwc_dostart()` chooses between hardware LLP and software-emulated multi-block mode, initializes the channel, and enables the hardware channel.
- Interrupts are handled by `dw_dma_interrupt()`, which schedules `dw_dma_tasklet()`; the tasklet scans channel interrupt bits, advances completed descriptors, handles errors, and starts the next queued work.
- Removal and PM helpers disable the controller, free resources, destroy the descriptor pool, unregister DMA Engine state, and shut down irq/tasklet activity.

## Dependencies
- Depends on DMA Engine core APIs, DMA pools, DMA mapping, `virt-dma`-style cookie handling conventions, PM runtime, IRQ/tasklet infrastructure, and the DW register definitions in `regs.h`.
- Consumes backend function pointers installed in `struct dw_dma` for initialize/suspend/resume/control-word preparation and device naming.

## Integration Points
- Provides the common implementation used by both `dw_dma_probe()` and `idma32_dma_probe()`.
- Exposes `dw_dma_filter()` so OF and ACPI helpers can translate firmware DMA requests into a concrete channel.
- Supplies the registered DMA Engine device that client drivers interact with for memcpy and slave transfers.

## Risks
- Queue and descriptor handling mix hardirq, tasklet, and spinlock contexts; race bugs here can cause leaks, duplicate completions, or stuck channels.
- Software LLP emulation is especially delicate because the driver must continue multi-block transfers through interrupts while tracking residue correctly.
- Probe/remove and suspend/resume paths rely on backend hooks and hardware disable sequencing; a mismatch can leave channels active during teardown.
- The code supports multiple hardware variants through function pointers, which keeps the core generic but also makes backend assumptions harder to audit locally.

## Test/Build Signals
- Build success validates broad compatibility with DMA Engine, PM runtime, IRQ, and register APIs.
- Runtime signals include verbose debug output for descriptor queueing/completion, register dumps on bad starts, and stable DMA channel registration.
- Good regression coverage includes slave transfers, descriptor residue reporting, software-LLP fallback, error interrupts, pause/resume, and suspend/resume across both generic and iDMA32 backends.
