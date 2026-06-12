# Research: sources/linux/drivers/dma/sa11x0-dma.c

## Purpose
This file implements the SA11x0 DMAengine driver. It virtualizes many logical peripheral endpoints onto six physical DMA channels, supports slave SG and cyclic transfers, schedules pending virtual channels onto free physical channels, and preserves hardware state across system sleep.

## Important APIs/Data Structures
- `struct sa11x0_dma_dev` is the controller object holding the DMAengine device, MMIO base, scheduler tasklet, global lock, pending-channel list, and six `sa11x0_dma_phy` physical channel objects.
- `struct sa11x0_dma_chan` is the virtual DMA channel exported to clients; it keeps the `virt_dma_chan`, native DDAR direction encoding, logical name, assigned physical channel, and status.
- `struct sa11x0_dma_phy` tracks hardware state for one physical channel: currently assigned vchan, loaded/done descriptors, SG indices, saved suspend state, and register base.
- `struct sa11x0_dma_desc` stores one SG or cyclic transfer, including native DDAR value, total size, period metadata, and the expanded SG array used to fit hardware transfer limits.
- Core APIs include `sa11x0_dma_prep_slave_sg()`, `sa11x0_dma_prep_dma_cyclic()`, `sa11x0_dma_device_config()`, `sa11x0_dma_issue_pending()`, `sa11x0_dma_tx_status()`, `sa11x0_dma_device_pause()`, `sa11x0_dma_device_resume()`, and `sa11x0_dma_device_terminate_all()`.

## Control Flow
- `sa11x0_dma_probe()` allocates the controller, maps registers, initializes the scheduler tasklet, clears all six physical channels, requests one IRQ per physical channel, advertises slave/cyclic capabilities, and registers the DMAengine device after creating all logical channels.
- Clients obtain channels through the DMAengine filter map `sa11x0_dma_map[]` and `sa11x0_dma_filter_fn()`, which match logical names such as `Ser4SSPTr`.
- `sa11x0_dma_device_config()` programs the channel's DDAR template from slave address, bus width, and burst size.
- `sa11x0_dma_prep_slave_sg()` and `sa11x0_dma_prep_dma_cyclic()` validate native direction and alignment, then expand user buffers into hardware-sized SG chunks that respect the controller's maximum size and alignment rules.
- `sa11x0_dma_issue_pending()` moves descriptors to the issued list; if the channel is not already bound to a physical channel, it adds the vchan to `chan_pending` and schedules the controller tasklet.
- `sa11x0_dma_tasklet()` first tries to continue or free already assigned physical channels, then allocates free physical channels to pending virtual channels, binds `c->phy`/`p->vchan`, and starts the first descriptor with `sa11x0_dma_start_txd()`.
- IRQs from each physical channel call `sa11x0_dma_irq()`, which acknowledges DONE/ERROR bits and advances SG loading/completion through `sa11x0_dma_complete()`, including cyclic callbacks at configured periods.
- Suspend/resume save and restore DCSR/DBS/DBT hardware state around system sleep.

## Dependencies
- Depends on `virt-dma`, standard DMAengine APIs, per-platform IRQ and MMIO resources, and the platform driver/PM core.
- Uses a static logical-channel naming table plus a DMA slave map so clients can request endpoints by name.
- No OF/ACPI translation layer is used here; integration is platform-device and filter-function based.

## Integration Points
- Exposes both `DMA_SLAVE` and `DMA_CYCLIC` capabilities.
- Integrates legacy SA11x0 peripherals through named logical endpoints mapped in `sa11x0_dma_map[]`.
- Virtual-to-physical channel scheduling is internal, so multiple client-visible channels compete for six hardware engines via the scheduler tasklet.

## Risks
- The scheduler is lock-sensitive: virtual-channel state, physical-channel state, and the pending queue are split across `vc.lock` and the device lock, so concurrency bugs would be hard to diagnose.
- Transfer splitting tries to avoid tiny tail segments while preserving alignment; mistakes here could corrupt SG layout or residue reporting.
- Pause/resume and terminate behavior differ depending on whether a vchan is already assigned a physical channel, creating corner cases around pending-but-unstarted work.
- Suspend/resume only restores active hardware context; bugs in saved state ordering could break in-flight transfers after resume.

## Test/Build Signals
- Build signal: registered by `subsys_initcall(sa11x0_dma_init)` with explicit module exit support and PM ops.
- Runtime signal: successful probe needs one MMIO resource plus six IRQs, and creates logical DMA channels corresponding to `chan_desc[]`.
- Functional signals include filter-based channel acquisition, SG/cyclic transfer completion via IRQs, scheduler tasklet activity, and successful suspend/resume of active channels.

