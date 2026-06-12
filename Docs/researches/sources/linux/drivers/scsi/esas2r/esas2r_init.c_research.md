# Research: sources/linux/drivers/scsi/esas2r/esas2r_init.c

## Purpose

`esas2r_init.c` owns adapter bring-up, resource allocation, PCI/MMIO setup, interrupt mode selection, communication-list initialization, firmware initialization messages, power management, chip reset, and teardown. It is the lifecycle implementation for `struct esas2r_adapter`.

## Important APIs/Data Structures

- `esas2r_init_adapter()` is the primary probe-time initializer. It sets DMA masks, initializes locks/waitqueues/lists, allocates request objects, maps PCI regions, allocates uncached coherent memory, initializes adapter structures, configures interrupts, checks firmware readiness, initializes hardware, claims IRQs, and starts the timer.
- `esas2r_initmem_alloc()` and `esas2r_initmem_free()` allocate aligned coherent DMA memory with tracked original allocation pointers.
- `alloc_vda_req()` allocates one VDA request buffer plus data buffer and assigns a request handle.
- `esas2r_map_regions()` and `esas2r_unmap_regions()` manage PCI BAR regions for register and data windows.
- `esas2r_setup_interrupts()` selects legacy or MSI mode; `esas2r_claim_interrupts()` requests the IRQ using the correct handler.
- `esas2r_get_uncached_size()` and `esas2r_init_adapter_struct()` lay out adapter-owned coherent memory and initialize target database, S/G descriptors, inbound/outbound lists, NVRAM pointer, discovery buffer, outbound copy pointer, request table, and AE requests.
- `esas2r_check_adapter()` performs firmware readiness detection, firmware API version selection, communication-list register programming, and outbound interrupt enablement.
- `esas2r_init_msgs()` and `esas2r_format_init_msg()` exchange VDA configuration init messages with firmware.
- `esas2r_init_adapter_hw()`, `esas2r_reset_adapter()`, `esas2r_reset_chip()`, `esas2r_power_down()`, and `esas2r_power_up()` manage hardware state transitions.
- `esas2r_kill_adapter()` and `esas2r_adapter_power_down()` free resources and remove sysfs/IRQ/DMA/PCI state.

## Control Flow

Probe-time initialization starts by clearing the adapter in host private data, selecting 64-bit or 32-bit DMA, creating queues and synchronization objects, allocating VDA request buffers, mapping hardware regions, disabling interrupts, and marking chip reset/discovery pending. After uncached memory and request/list structures are initialized, the driver disables chip interrupts at the device, probes firmware with a forced interrupt, programs inbound/outbound communication-list registers, sends initialization messages, posts AE requests, reads flash/NVRAM metadata, runs discovery, claims host interrupts, enables chip interrupts, and starts the timer when not degraded.

Power-down disables interrupts and heartbeat, asks firmware to bring the message interface down, optionally sends a power-down doorbell, marks reset/discovery pending, aborts or drains outstanding I/O, and removes discovered targets. Power-up remaps/reinitializes PCI configuration, checks the adapter, reinitializes hardware, reposts reset AE state, and clears power-management flags. Teardown calls power-down, removes sysfs files, frees IRQ/MSI, communication lists, S/G lists, VDA request DMA memory, workqueues, uncached memory, and PCI state.

## Dependencies

The file depends on `esas2r.h` for all adapter state, register constants, request helpers, init message structures, flash/NVRAM functions, discovery functions, interrupt handlers, tasklet/timer helpers, and target database APIs. It depends on Linux PCI, DMA, IRQ, SCSI host, tasklet, timer, semaphore, and power-management APIs through the header.

## Integration Points

- Interrupt handling is wired by selecting `esas2r_interrupt` or `esas2r_msi_interrupt` during IRQ claim.
- Request I/O depends on inbound/outbound list memory and `a->build_sgl` being set according to firmware API version.
- Discovery is invoked during hardware init and power-up, with `AF_DISC_PENDING` coordinating deferred target reporting.
- Flash and NVRAM paths depend on coherent memory regions and `a->nvram`, `a->disc_buffer`, and data-window mapping.
- Reset handling integrates with `esas2r_process_adapter_reset()`, target database removal, AE reposting, and heartbeat control.

## Risks

- Resource lifetime is complex: some allocations are attached to lists, some are embedded in `uncached`, and request DMA buffers have separate descriptors. Partial initialization failures must route through teardown safely.
- `alloc_ordered_workqueue()` uses `a->index` before `a->index` is assigned in `esas2r_init_adapter()`, so naming may not reflect the final adapter index.
- Communication-list register setup assumes firmware responds to doorbells within hard-coded timeouts. Hardware or firmware stalls move the adapter into degraded mode.
- Firmware API version detection changes `max_vdareq_size`, legacy mode flag, and S/G builder. Inconsistent values would corrupt requests.
- Power management reuses much of first initialization while preserving adapter allocations, so flags such as `AF_FIRST_INIT`, `AF_POWER_MGT`, `AF_CHPRST_PENDING`, and `AF_DISC_PENDING` must be balanced.
- Teardown removes SCSI host state late, after PCI/device resources are being disabled; ordering errors could expose stale state to callbacks.

## Test/Build Signals

There are no unit tests in this file. Compile-time signals include references to PM ops, IRQ handlers, request builders, flash/NVRAM routines, and discovery functions. Runtime signals include successful DMA mask logging, IRQ claim logs, firmware revision population, discovery completion, timer startup, and absence of degraded-mode messages during normal initialization.
