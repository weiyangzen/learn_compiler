# Research: sources/linux/drivers/dma/at_xdmac.c

## Purpose
This file implements the dmaengine driver for Atmel/Microchip's Extensible DMA Controller (XDMAC). It supports slave scatter-gather, cyclic slave transfers, interleaved memory transfers, memcpy, memset, memset over scatterlists, runtime PM-aware descriptor execution, and system sleep resume for active cyclic channels.

## Important APIs and data structures
- `struct at_xdmac`: controller-global state with the dmaengine device, register base, IRQ, clock, runtime PM save state, descriptor DMA pool, hardware layout variant, and flexible array of channels.
- `struct at_xdmac_chan`: per-channel state with raw `dma_chan`, channel registers, routing/config fields (`perid`, `perif`, `memif`, `cfg`), saved PM state, interrupt snapshot, status bits, tasklet, slave config, spinlock, transfer queue, and free descriptor list.
- `struct at_xdmac_desc`: DMA-pool-allocated software/hardware descriptor containing the hardware linked-list descriptor (`struct at_xdmac_lld`), dmaengine header, per-transfer descriptor chain, active flag, total transfer size, and queue linkage.
- Layout descriptors `at_xdmac_sama5d4_layout` and `at_xdmac_sama7g5_layout` abstract register-map differences and AXI configuration support across SoCs.
- Preparation hooks: `at_xdmac_prep_slave_sg()`, `at_xdmac_prep_dma_cyclic()`, `at_xdmac_prep_interleaved()`, `at_xdmac_prep_dma_memcpy()`, `at_xdmac_prep_dma_memset()`, and `at_xdmac_prep_dma_memset_sg()`.
- Runtime helpers: `at_xdmac_start_xfer()`, `at_xdmac_issue_pending()`, `at_xdmac_tx_status()`, `at_xdmac_device_pause()`, `at_xdmac_device_resume()`, `at_xdmac_device_terminate_all()`, `at_xdmac_alloc_chan_resources()`, and `at_xdmac_free_chan_resources()`.
- IRQ/tasklet path: `at_xdmac_interrupt()`, `at_xdmac_tasklet()`, `at_xdmac_handle_error()`, `at_xdmac_handle_cyclic()`, and `at_xdmac_advance_work()`.

## Control flow
`at_xdmac_probe()` discovers the global IRQ and MMIO base, reads the number of channels from hardware or DT fallback, allocates the flexible controller object, selects the correct layout from OF match data, acquires the clock, requests the IRQ, enables the clock, creates a DMA pool for descriptors, sets up the dmaengine capability mask, initializes runtime PM, disables all channels/interrupts, initializes every channel object and tasklet, registers the dmaengine device, registers the OF DMA controller, and finally applies AXI arbitration policy if the SoC layout supports it.

Channel resource allocation is explicit. `at_xdmac_alloc_chan_resources()` verifies the channel is idle, preallocates a configurable number of pooled descriptors, and initializes cookie tracking. Preparation helpers then either reuse pooled descriptors or allocate more on demand via `at_xdmac_get_desc()`. Each prep path builds one or more hardware linked descriptors, chains them with `at_xdmac_queue_desc()`, records total transfer size on the first descriptor, and returns the first descriptor's dmaengine header.

Execution is queue-based rather than immediate. `at_xdmac_tx_submit()` appends the first descriptor of a transfer to `xfers_list`. `at_xdmac_issue_pending()` calls `at_xdmac_advance_work()`, which starts the head transfer when the channel is idle. `at_xdmac_start_xfer()` takes a runtime PM reference, programs CNDA/CNDC/CC and interrupt enables, marks the transfer active, and enables the channel globally.

Completion is split between hard IRQ and tasklet. The IRQ handler identifies which channels raised interrupts, snapshots each channel's masked interrupt status, disables a channel immediately on certain bus errors, and schedules the tasklet. The tasklet handles two cases: cyclic transfers only invoke the prepared callback for each block interrupt; non-cyclic transfers complete the head cookie, run dependencies, move all underlying descriptors back to the free list, advance the next queued transfer, and drop the runtime PM reference gained when the transfer started.

Power-management control is unusually rich. Runtime PM reference counts are tied to active descriptors. System suspend saves channel/global state, forcibly pauses cyclic channels if users did not, disables the controller, and shuts off the clock. Resume restores clocks, interrupts, channel state, and in-flight cyclic descriptor pointers so long-running audio or peripheral streams can continue.

## Dependencies
- Linux dmaengine core.
- DMA pool API for aligned hardware descriptors.
- OF DMA translation and AT91 XDMAC DT binding macros for extracting peripheral IDs and interface routing.
- Clock, IRQ, tasklet, and runtime PM frameworks.
- Platform-specific layout data selected from the OF match table.

## Integration points
- Registers a `platform_driver` named `at_xdmac` with OF matches for `atmel,sama5d4-dma` and `microchip,sama7g5-dma`.
- Exposes a wide dmaengine capability set: `DMA_CYCLIC`, `DMA_INTERLEAVE`, `DMA_MEMCPY`, `DMA_MEMSET`, `DMA_MEMSET_SG`, `DMA_SLAVE`, and `DMA_PRIVATE`.
- Uses `at_xdmac_xlate()` to assign `perid`, `perif`, and `memif` to a chosen slave channel based on DT cells.
- Runtime PM and system PM are part of the contract; transfer lifecycle code increments and decrements PM references as descriptors become active or are suspended.

## Risks
- Residue calculation in `at_xdmac_tx_status()` is complex and depends on consistent readings of CNDA, CUBC, and INITD without pausing the channel. Failures fall back to `DMA_ERROR`.
- Descriptor reuse is aggressive. Bugs in `descs_list`, `xfers_list`, or free-list splicing can corrupt future transfers rather than failing immediately.
- Several memory-to-memory and memset paths intentionally use synthetic `PERID(0x7f)` and layout-specific interface assumptions. These comments call out hardware errata and portability constraints directly.
- Error handling cannot propagate detailed failure status through normal completion APIs, so `at_xdmac_handle_error()` logs loudly and continues queue management, which may obscure root-cause analysis for clients.
- Suspend/resume of cyclic channels depends on careful distinction between user-visible pause state and internally forced pause state; mismatches here could resume a channel in the wrong state.

## Test/build signals
- Build signals include `subsys_initcall(at_xdmac_init)`, PM op tables, and OF match data for multiple hardware layouts.
- Runtime success signals are descriptor-pool creation, dmaengine registration, OF DMA controller registration, successful runtime PM enablement, and per-channel tasklet setup.
- Failure signals include invalid channel counts, inability to request the shared IRQ or clock, invalid slave configuration, inability to preallocate descriptors, and explicit read/write/request-overflow error logs from the IRQ/tasklet path.
