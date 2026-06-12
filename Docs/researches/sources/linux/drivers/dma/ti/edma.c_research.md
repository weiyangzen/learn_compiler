# Research: sources/linux/drivers/dma/ti/edma.c

## Purpose
This file implements the TI EDMA3 controller as a DMAengine provider for slave, cyclic, memcpy, and interleaved transfers, depending on platform mode and channel assignment. It handles PaRAM slot management, event queue configuration, interrupt/error processing, DT-based channel topology, and optional memcpy-channel separation.

## Important APIs/Data Structures
- `struct edmacc_param`: exact hardware PaRAM slot image.
- `struct edma_pset`: one transfer fragment with length, tracked address, and PaRAM contents.
- `struct edma_desc`: `virt_dma_desc` plus direction, cyclic/polled flags, processed-count bookkeeping, residue accounting state, and flex-array `pset[]`.
- `struct edma_chan`: one logical DMA channel with virt-dma state, allocated slot IDs, trigger mode, assigned transfer controller, and active descriptor pointer.
- `struct edma_cc`: controller object with MMIO base, hardware geometry, slot/channel bitmaps, registered DMAengine devices, channel array, transfer-controller list, and dummy slot.
- Core helpers: `edma_alloc_slot`, `edma_free_slot`, `edma_link`, `edma_start`, `edma_stop`, `edma_execute`, `edma_residue`.
- DMAengine hooks: `edma_prep_slave_sg`, `edma_prep_dma_memcpy`, `edma_prep_dma_interleaved`, `edma_prep_dma_cyclic`, `edma_issue_pending`, `edma_tx_status`, `edma_alloc_chan_resources`, `edma_free_chan_resources`, `edma_terminate_all`, `edma_slave_config`, `edma_dma_pause`, `edma_dma_resume`.
- Platform/OF hooks: `edma_probe`, `of_edma_xlate`, `edma_filter_fn`, `edma_setup_info_from_dt`, `edma_xbar_event_map`.

## Control Flow
- Probe detects legacy vs TPCC DT binding, gathers SoC info from DT, maps the controller registers, powers the device, reads hardware geometry from `EDMA_CCCFG`, allocates channel/slot bookkeeping, installs completion and error IRQ handlers, allocates a dummy slot, programs queue priorities, initializes DMAengine device objects, and registers DMA providers plus the OF controller.
- Channel resource allocation claims a hardware channel, allocates the entry PaRAM slot, maps channel-to-slot linkage, and binds the channel to either the slave device or the optional memcpy device.
- Prep functions translate client requests into one or more PaRAM sets:
  - `edma_prep_slave_sg` converts SG segments into PaRAM entries and adds intermediate interrupts every `MAX_NR_SG`.
  - `edma_prep_dma_memcpy` packs a memcpy into one or two PaRAM entries depending on size/alignment.
  - `edma_prep_dma_interleaved` builds a single memory-to-memory strided transfer.
  - `edma_prep_dma_cyclic` emits one PaRAM per period plus a loop-back entry, with a special fallback for large period counts.
- `edma_execute` writes up to `MAX_NR_SG` PaRAM sets into the allocated hardware slots, links them, starts or resumes the channel, and handles missed-event recovery.
- Completion IRQs clear IPR bits and call `edma_completion_handler`, which either emits cyclic callbacks, finalizes a completed descriptor, or advances to the next SG window while updating residue tracking.
- Error IRQs inspect EMR/QEMR/CCERR state, clear error sources, and either mark a missed event for deferred recovery or retrigger the active channel immediately.
- `tx_status` reports residue from live hardware positions or queued descriptors and can complete polled transfers when residue reaches zero.
- Suspend disables per-channel interrupts; resume rebuilds queue priorities, shadow access, interrupt enables, and slot mappings.

## Dependencies
- Linux virt-dma framework and DMAengine core.
- TI EDMA platform data / DT metadata (`struct edma_soc_info`, queue priorities, reserved ranges, memcpy channel lists).
- Optional OF xbar programming via `ti,edma-xbar-event-map` in legacy mode.
- Runtime PM for the TPCC and a separate lightweight TPTC platform driver used to power transfer controllers.

## Integration Points
- Exposes a slave DMAengine device on all builds and optionally a separate memcpy/interleaved DMAengine device when `memcpy_channels` are defined.
- OF clients use `of_edma_xlate`; in TPCC mode the second argument can choose a transfer controller queue.
- Legacy filter-based clients can request channels through `edma_filter_fn`, which marks the channel as hardware-triggered.
- Reserved slots/channels from DT protect DSP or firmware-owned resources from Linux allocation.

## Risks
- Residue accounting mixes callback-updated state with direct PaRAM position reads; it is sophisticated but sensitive to missed events and hardware update timing.
- Cyclic mode rejects buffers requiring more than `MAX_NR_SG` periods unless the burst size matches the period length; some audio clients may hit this limitation.
- Error recovery uses both immediate retrigger and deferred `missed` handling; wrong classification could recurse or stall transfers.
- Legacy mode can expose memcpy on the slave device itself, which the code explicitly warns may be unreliable.
- Correct operation depends on channel/slot reservation data being accurate; bad DT can cause Linux to clobber DSP-owned resources or fail allocations.

## Test/Build Signals
- Build-time signals: two platform drivers (`edma` and `edma3-tptc`), OF match tables for legacy and TPCC bindings, and optional `CONFIG_OF` logic.
- Runtime success indicators: probe banner, successful IRQ registration, dummy slot allocation, and DMAengine device registration.
- Runtime failure indicators: `CCERR`/`EMR` logs, memcpy disabled notices, slot allocation failures, incomplete `dma-channel-mask` warnings, and PM bring-up errors.

