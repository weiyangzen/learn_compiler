# Research: sources/linux/drivers/dma/pxa_dma.c

## Purpose
`pxa_dma.c` implements the Marvell PXA peripheral DMA controller as a dmaengine provider. It supports memcpy, slave scatter-gather transfers, cyclic transfers, channel/requestor mapping, residue reporting, and optional debugfs inspection for active descriptors and register state.

## Important APIs and Data Structures
- `struct pxad_desc_hw`: 16-byte hardware descriptor with next-pointer, source, target, and command fields.
- `struct pxad_desc_sw`: software wrapper holding a `virt_dma_desc`, transfer length, misalignment/cyclic flags, the first DMA address, and an array of coherent hardware descriptors.
- `struct pxad_phy`: represents a physical DMA channel with MMIO base, channel index, and current bound virtual channel.
- `struct pxad_chan`: virtual dmaengine channel with runtime slave configuration, assigned requestor (`drcmr`), priority, optional bound `pxad_phy`, descriptor pool, bus-error cookie, and waitqueue for synchronization.
- `struct pxad_device`: controller-wide state containing the dmaengine device, MMIO base, physical-channel table, and optional debugfs roots.
- Core dmaengine hooks include `pxad_prep_memcpy()`, `pxad_prep_slave_sg()`, `pxad_prep_dma_cyclic()`, `pxad_tx_submit()`, `pxad_issue_pending()`, `pxad_tx_status()`, `pxad_terminate_all()`, and `pxad_config()`.

## Control Flow
- Probe in `pxad_probe()` allocates controller state, maps registers, reads DT or platform-data channel/requestor counts, sets dmaengine capabilities, initializes physical IRQ routing with `pxad_init_phys()`, creates one virtual channel per physical channel, and registers the controller with dmaengine and optionally OF DMA.
- Prep functions allocate a variable-length software descriptor plus `nb_desc + 1` hardware descriptors. The extra descriptor is an "updater" programmed by `set_updater_desc()` so software can infer completion by checking whether it self-modified the previous descriptor.
- `pxad_tx_submit()` assigns the cookie, tries "hot chaining" onto a still-running physical channel when alignment constraints permit, or queues the transfer on `desc_submitted`.
- `pxad_issue_pending()` moves queued descriptors into the issued list and either hot-chains them or launches the first descriptor by programming `DDADR` and enabling the physical channel.
- Interrupts arrive either per-channel or aggregated. `pxad_chan_handler()` clears DCSR status, walks issued descriptors, completes cyclic callbacks or one-shot transactions, records bus errors, and relaunches the next issued descriptor if the channel stopped cleanly.
- `pxad_tx_status()` reports `DMA_ERROR` on the stored bus-error cookie and otherwise computes residue with `pxad_residue()` by comparing current source/target MMIO pointers against descriptor boundaries.
- Removal cleans up debugfs and channel tasklets; resource teardown is mostly per-channel through dmaengine callbacks.

## Dependencies
- Linux dmaengine virtual-channel helpers via `virt-dma.h` and internal `dmaengine.h`.
- Platform and DT DMA infrastructure via `platform_device`, `of_dma_controller_register()`, `dma_get_any_slave_channel()`, and optional `mmp_dma_platdata`.
- DMA-coherent descriptor allocation through `dma_pool_create()` / `dma_pool_alloc()`.
- Optional debugfs support guarded by `CONFIG_DEBUG_FS`.

## Integration Points
- Registers as `"pxa-dma"` with OF compatible `"marvell,pdma-1.0"` and also supports classic platform-data consumers.
- Exposes OF DMA translation through `pxad_dma_xlate()` and non-DT selection via `pxad_filter_fn()`, both of which bind requestor IDs and priorities into virtual channels.
- Advertises `DMA_SLAVE`, `DMA_MEMCPY`, `DMA_CYCLIC`, and `DMA_PRIVATE`, with descriptor reuse enabled and residue granularity reported per descriptor.
- Debugfs integration provides `state`, `channels/*/state`, `channels/*/descriptors`, and `channels/*/requesters` views for runtime diagnosis.

## Risks
- Completion detection relies on the updater descriptor mutating memory in a specific way; if hardware behavior differs, software may mis-detect done versus in-flight descriptors.
- Hot chaining forbids alignment-mode transitions mid-stream; mixed aligned/misaligned workloads can stall chaining and depend on stop/relaunch behavior.
- `pxad_terminate_all()` forcefully detaches the physical channel and frees queued descriptors, so attached peripherals must already be quiesced.
- Residue calculation reads current MMIO pointers and infers position from descriptor layout; races around descriptor completion are handled with barriers but still subtle.

## Test and Build Signals
- Built as `module_platform_driver(pxad_driver)`.
- Debugfs output is the primary built-in observability mechanism for descriptor chains, requestor routing, and live register state.
- Probe logs report initialized channel/requestor counts; OF registration success is required for DT consumers.
- No dedicated self-tests appear in the file; practical validation comes from successful interrupt-driven transfer completion, residue reporting, and debugfs inspection on hardware.
