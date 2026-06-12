# Research: sources/linux/drivers/dma/stm32/stm32-mdma.c

## Purpose
This driver implements the STM32 MDMA controller as a Linux DMAengine provider for memory-to-memory, slave scatter-gather, and cyclic transfers. It translates DMAengine requests into STM32 MDMA hardware descriptor chains, handles linked-list execution and interrupt completion, and exposes the controller through device tree via `of_dma_controller_register()`.

## Important APIs and Data Structures
`struct stm32_mdma_device` is the controller-wide state. It owns the MMIO base, clock, IRQ, channel count, request-line count, reserved secure-channel bitmap, and the per-channel `struct stm32_mdma_chan` array. The optional `ahb_addr_masks[]` table is used to decide whether source or destination traffic should be tagged as AHB in `CTBR`.

`struct stm32_mdma_chan` is the DMAengine-facing virtual channel. It embeds `struct virt_dma_chan`, stores the currently running descriptor, cached DMA slave configuration, parsed channel configuration from device tree or peripheral config, and runtime state such as `busy`, `curr_hwdesc`, and memory burst/width data used for residue rounding.

`struct stm32_mdma_desc` and `struct stm32_mdma_hwdesc` model software and hardware descriptors. `stm32_mdma_alloc_desc()` allocates a flexible-array descriptor plus one DMA-pool-backed hardware descriptor per segment or period. Each hardware node contains the full MDMA register image (`ctcr`, `cbndtr`, `csar`, `cdar`, `cbrur`, `clar`, `ctbr`, `cmar`, `cmdr`) so `stm32_mdma_start_transfer()` can program the first node directly and let hardware follow `CLAR` links.

Key DMAengine hooks are:
- `stm32_mdma_prep_slave_sg()`
- `stm32_mdma_prep_dma_cyclic()`
- `stm32_mdma_prep_dma_memcpy()`
- `stm32_mdma_issue_pending()`
- `stm32_mdma_tx_status()`
- `stm32_mdma_pause()`, `stm32_mdma_resume()`, `stm32_mdma_terminate_all()`, `stm32_mdma_synchronize()`

Configuration helpers worth noting:
- `stm32_mdma_set_xfer_param()` derives bus widths, increment modes, burst values, trigger mode, and software-vs-hardware request behavior from `dma_slave_config` plus the per-channel transfer config bitfield.
- `stm32_mdma_slave_config()` optionally interprets `peripheral_config` as `struct stm32_mdma_dma_config`, enabling the special mode where a normal STM32 DMA stream triggers MDMA and supplies mask-clear registers.

## Control Flow
Probe starts in `stm32_mdma_probe()`. The driver reads `dma-channels`, `dma-requests`, and `st,ahb-addr-masks` from firmware, maps registers, enables the functional clock, optionally toggles reset, populates `dma_device` capabilities and callbacks, initializes each `virt_dma_chan`, requests the shared IRQ, registers with DMAengine, and finally publishes the OF DMA controller.

Descriptor preparation is split by workload type. `stm32_mdma_prep_slave_sg()` allocates one hardware node per scatterlist entry and calls `stm32_mdma_setup_xfer()`, which validates block lengths, picks addresses based on transfer direction, computes MDMA register fields through `stm32_mdma_set_xfer_param()`, and links nodes with `stm32_mdma_setup_hwdesc()`. `stm32_mdma_prep_dma_cyclic()` builds a ring by pointing the last node back to the first and enables block-transfer interrupts so period callbacks can fire. `stm32_mdma_prep_dma_memcpy()` follows the same descriptor-chain idea but switches the controller into software-request memory-to-memory mode.

Execution begins in `stm32_mdma_issue_pending()`. If the virtual queue has work and the channel is idle, `stm32_mdma_start_transfer()` removes the next `virt_dma_desc`, copies the first hardware descriptor into live channel registers, clears stale status, enables the channel, and asserts `SWRQ` when software-triggered memory-to-memory mode is selected.

Completions are interrupt-driven. `stm32_mdma_irq_handler()` identifies the firing channel via `GISR0`, reads `CISR`, masks out the request-active bit used by m2m-hw mode, and services error, complete, block-repeat, block-transfer, and linked-list-transfer flags. End-of-descriptor completion calls `stm32_mdma_xfer_end()`, which completes the cookie, clears `busy`, and immediately starts the next queued transfer. Cyclic block interrupts only advance `curr_hwdesc` and issue `vchan_cyclic_callback()`.

Pause and teardown paths disable interrupts first, then try to stop hardware cleanly. `stm32_mdma_disable_chan()` clears `CCR_EN` and polls for `CTCIF`; `stm32_mdma_stop()` also clears pending status and drops `busy`. `stm32_mdma_terminate_all()` terminates the active descriptor, stops hardware if needed, drains queued descriptors, and frees them through virt-dma helpers.

## Dependencies
This file depends directly on Linux DMAengine and virt-dma infrastructure, including `struct dma_device`, `struct dma_slave_config`, `virt_dma_desc`, `vchan_*()` helpers, and DMA residue reporting. It also relies on DMA pools for hardware descriptor storage, runtime PM for clock gating, platform-device resource management, reset control, OF DMA translation, and register polling helpers such as `readl_relaxed_poll_timeout_atomic()`.

The implementation assumes STM32 MDMA register semantics defined by the local bitfield macros. It does not depend on sibling project code outside generic kernel subsystems and `../virt-dma.h`.

## Integration Points
Device tree is the primary integration surface. `stm32_mdma_of_xlate()` expects five DMA specifier arguments: request line, priority level, transfer configuration, mask address, and mask data. `stm32_mdma_probe()` also consumes `dma-channels`, `dma-requests`, and `st,ahb-addr-masks`.

Peripheral drivers integrate through standard DMAengine APIs plus `dma_slave_config`. A special integration path exists for STM32 DMA-triggered MDMA transfers: clients populate `peripheral_config` with `struct stm32_mdma_dma_config`, allowing this driver to configure trigger request selection and interrupt-flag clearing coordination with the regular STM32 DMA engine.

Power-management integration is explicit. Runtime suspend/resume toggles the clock, while system suspend rejects sleep if any channel still has `CCR_EN` set.

## Risks
The driver is sensitive to alignment, burst-size, and block-length constraints. `stm32_mdma_set_xfer_param()` rejects unsupported bus widths and oversized `maxburst * buswidth` combinations; callers that misconfigure `dma_slave_config` will fail at preparation time.

Stop and pause paths rely on hardware acknowledging `CTCIF` within a bounded poll. If the engine wedges, `stm32_mdma_disable_chan()` returns `-EBUSY`, which can leave teardown partially complete.

Cyclic and m2m-hw modes are stateful. The code forbids queueing new work while a cyclic descriptor remains active, and the m2m-hw path conditionally suppresses mask-clear programming for MEM_TO_DEV transfers. Those special cases are easy integration hazards if a client assumes generic SG semantics.

Residue reporting is approximate at burst granularity. `stm32_mdma_desc_residue()` reconstructs remaining bytes from `CLAR` and `CBNDTR`, then rounds up to a memory-burst multiple when `mem_burst` is configured, so callers should not expect byte-exact precision in every case.

## Test and Build Signals
Build-wise, the file is a self-contained platform DMAengine driver with standard module metadata and `subsys_initcall(stm32_mdma_init)`, so successful kernel compilation requires the STM32 MDMA platform configuration plus the generic DMAengine, OF, PM-runtime, clock, and reset subsystems.

Behavioral signals inside the file suggest the intended validation points:
- successful `dmaenginem_async_device_register()` and `of_dma_controller_register()` during probe
- no timeout from `stm32_mdma_disable_chan()` during pause/terminate
- correct cyclic callbacks on `BTIF`
- clean cookie completion on `CTCIF`
- suspend refusal with `-EBUSY` if any channel is still enabled

The file contains extensive `dev_dbg()` register and hardware-descriptor dumps, which are the main built-in observability aids for bring-up and failure analysis.
