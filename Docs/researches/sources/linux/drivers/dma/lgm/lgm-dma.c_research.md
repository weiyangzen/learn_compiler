# Research: sources/linux/drivers/dma/lgm/lgm-dma.c

## Purpose
`lgm-dma.c` implements the Intel Lightning Mountain DMA controller driver. It configures controller-wide and per-channel registers, exposes slave-DMA services through DMAengine, handles both descriptor-in-memory and hardware-descriptor modes across multiple hardware revisions, and registers as a built-in OF platform driver.

## Important APIs/Data Structures
- Top-level objects: `struct ldma_dev`, `struct ldma_chan`, `struct ldma_port`, `struct ldma_inst_data`, `struct dw2_desc`, and `struct dw2_desc_sw`.
- Device/channel configuration helpers: `ldma_dev_cfg()`, `ldma_chan_cfg()`, `ldma_port_cfg()`, `ldma_dev_init()`, `ldma_parse_dt()`, and many `ldma_dev_*`/`ldma_chan_*` register helpers.
- DMAengine hooks: `ldma_alloc_chan_resources()`, `ldma_free_chan_resources()`, `ldma_prep_slave_sg()`, `ldma_issue_pending()`, `ldma_terminate_all()`, `ldma_pause_chan()`, `ldma_resume_chan()`, `ldma_tx_status()`, and `ldma_synchronize()`.
- Completion path: `dma_interrupt()`, `dma_chan_irq()`, and deferred `dma_work()`.
- Probe path: `intel_ldma_probe()` with version-specific initialization through `ldma_init_v22()`, `ldma_dma_init_v22()`, and `ldma_dma_init_v3X()`.

## Control Flow
- Probe allocates the controller object, maps registers, powers the engine through optional clock/reset controls, reads hardware ID fields to discover revision/channel/port counts, sets the DMA mask, and performs v2.2-specific IRQ/workqueue setup if needed.
- DT parsing populates global flags such as byte enable, descriptor fetch-on-demand, polling counts, burst defaults, and endian configuration.
- `ldma_dev_init()` resets the engine, applies global config, initializes all ports, then initializes all enabled channels from the DT channel mask.
- For v2.2 hardware, software allocates descriptor pools and submits SW-built `dw2_desc` chains; interrupts queue per-channel work that completes cookies and invokes callbacks.
- For newer revisions, `ldma_prep_slave_sg()` can hand descriptor ownership directly to hardware using client-provided DMA descriptors through `ldma_chan_desc_cfg()`, and `ldma_issue_pending()` mostly ensures the channel is turned on.
- OF DMA translation optionally updates client-specific channel/port/burst bindings before returning a slave channel.

## Dependencies
- Depends on DMAengine, `virt-dma`, OF DMA translation, clock/reset frameworks, IRQ handling, workqueues, and optional device properties.
- Uses extensive MMIO bitfield programming defined locally in the file rather than a separate register header.

## Integration Points
- Registered through `of_dma_controller_register()` so DT consumers can bind channel IDs and optional port/burst parameters.
- Advertises `DMA_SLAVE`; v2.2 additionally wires config/synchronize/residue semantics appropriate for software-managed descriptors.
- `lgm/Kconfig` and `lgm/Makefile` are the build-time entry points for this implementation.

## Risks
- The driver has substantial bifurcation between DMA revision 2.2 and later 3.x-style hardware; changes must preserve both execution models.
- Register programming is spread across many helpers with `dev_lock` protection, so partial updates or lockless changes can desynchronize device state.
- Descriptor mode differences (`DEVICE_ALLOC_DESC`, hardware-owned descriptors, SRAM descriptors) increase the chance of configuration drift between client expectations and hardware setup.
- The driver is built with `builtin_platform_driver`, so initialization order matters for clients expecting channels during early platform bring-up.

## Test/Build Signals
- No explicit self-tests exist; health is inferred from successful probe, IRQ registration, OF DMA controller registration, and client transfer completion.
- `COMPILE_TEST` from Kconfig helps with build coverage on non-target platforms.
- For v2.2, ordered workqueue creation and IRQ-driven completion are concrete runtime signals; for newer revisions, successful descriptor handoff and channel on/off sequencing are the main indicators.
