# Research: sources/linux/drivers/s390/net/ism_drv.c

## Purpose

`ism_drv.c` implements the s390 ISM PCI driver and exposes ISM functionality to the DIBS subsystem. It registers a PCI driver, initializes ISM command/event resources, manages DMB memory, translates interrupts/events to DIBS clients, and provides DIBS operations for remote GID queries, VLAN IDs, DMB registration, data movement, and signaling.

## Important APIs and Data Structures

The PCI-facing entry points are `ism_probe()`, `ism_remove()`, `ism_init()`, and `ism_exit()`. The central command helper is `ism_cmd()`, with wrappers for query, SBA/IEQ registration, local GID read, remote GID query, VLAN updates, DMB register/unregister, IEQ signaling, and data movement.

The DIBS operation table `ism_ops` exposes `get_fabric_id`, `query_remote_gid`, `max_dmbs`, `register_dmb`, `unregister_dmb`, `move_data`, `add_vlan_id`, `del_vlan_id`, and `signal_event`. Runtime state is stored in `struct ism_dev` from `ism.h`, plus DIBS objects and client arrays.

## Control Flow

Module init creates an s390 debug area and registers the PCI driver. Probe allocates `struct ism_dev`, enables PCI memory access, requests regions, configures 64-bit coherent DMA and segment limits, allocates a DIBS device, initializes ISM resources, reads the local GID, names the DIBS device, and registers it with DIBS.

`ism_dev_init()` allocates an MSI vector, requests the IRQ, registers the summary-bit area, registers the interrupt event queue, and queries device info. Remove reverses the DIBS registration, ISM resource setup, PCI resources, and private allocation.

Command execution is serialized by `ism->cmd_lock`: payload is written first, header second, the response header is read, and then the response payload is read if the device return code is zero. Interrupt handling clears summary/event bits, finds pending DMB bits, maps DMB indexes to DIBS client IDs, invokes client IRQ callbacks, and dispatches IEQ events to subscribed clients.

## Dependencies

The file depends on Linux PCI, DMA, IRQ, module, device, processor/debug facilities, and DIBS APIs. It uses hardware layouts and low-level zPCI helpers from `ism.h`. It also uses folio allocation and DMA mapping for DMB memory.

## Integration Points

DIBS clients interact through the `ism_ops` table and receive IRQ/event callbacks from `ism_handle_irq()` and `ism_handle_event()`. `ism.h` supplies all command structures and inline zPCI accessors. PCI core calls probe/remove based on the ISM PCI device table.

## Risks

Resource ordering is critical: interrupts are enabled after `ism->dibs` and DIBS ops are prepared but before DIBS clients are added. DMB allocation uses an ISM bitmap offset and stores client IDs in an offset-adjusted array, so off-by-one errors can notify the wrong client. `ism_alloc_dmb()` frees an allocated folio with `kfree(dmb->cpu_addr)` on the error path, which is worth scrutiny because the success cleanup uses `folio_put()`. Interrupt handling runs under `dibs->lock` while invoking client callbacks, so callback locking behavior matters.

## Test and Build Signals

Build signals include successful PCI driver compilation and DIBS symbol resolution. Runtime signals include debug area registration, successful PCI probe, MSI allocation, SBA/IEQ registration, local GID population, DIBS device registration, DMB register/unregister cycles, correct client IRQ callbacks for DMB bits, event translation to DIBS event types/subtypes, and clean remove/unload without leaked DMA mappings or IRQs.
