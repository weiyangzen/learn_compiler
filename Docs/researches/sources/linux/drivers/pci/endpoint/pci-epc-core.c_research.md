# Research: sources/linux/drivers/pci/endpoint/pci-epc-core.c

## Purpose
`pci-epc-core.c` implements the central PCI Endpoint Controller library. It registers the `pci_epc` class, creates and destroys EPC devices, exposes exported wrappers around controller operations, manages EPF attachment, and broadcasts EPC lifecycle events to bound endpoint functions.

## Important APIs/Data Structures
The core object is `struct pci_epc`, whose important fields include `dev`, `ops`, locks, `pci_epf` list, function-number bitmap, `max_functions`, optional `max_vfs`, endpoint memory windows, configfs group, domain number, and `init_complete`. Exported APIs include `pci_epc_get()`, `pci_epc_put()`, BAR helper selection, feature lookup, start/stop, IRQ raise, MSI/MSI-X set/get, address map/unmap, `pci_epc_mem_map()`/`unmap()`, BAR set/clear, header write, EPF add/remove, lifecycle notifications, and EPC creation/destruction.

## Control Flow
Module init registers the `pci_epc` class. Controller drivers create EPCs with `__pci_epc_create()` or devres-managed `__devm_pci_epc_create()`, which allocate and initialize the device, assign a PCI domain when supported, register the class device, and add a configfs controller group.

Most exported operations validate the EPC and function/virtual-function numbers, check whether the controller op exists, serialize through `epc->lock`, and call the low-level op. EPF attachment uses `list_lock`, allocates a function number from `function_num_map`, records primary or secondary EPC pointers in the EPF, and links it into the EPC's EPF list. Notification helpers iterate that list and call EPF event callbacks under each EPF lock.

`pci_epc_mem_map()` combines mapping alignment, EPC memory allocation, and controller address mapping into a single helper, recording all mapping offsets and sizes in `struct pci_epc_map`.

## Dependencies
This file depends on the endpoint function library, endpoint configfs library, PCI domain helpers, device model class APIs, module ownership, mutexes, and controller-specific `struct pci_epc_ops` implementations.

## Integration Points
EPC hardware drivers register through this file. EPF drivers use its exported symbols for BAR setup, headers, IRQs, outbound mappings, and lifecycle coordination. Configfs uses `pci_epc_start()` and `pci_epc_stop()` via `pci-ep-cfs.c`. EPC drivers call lifecycle notification helpers when link, init, deinit, or bus-master-enable events occur.

## Risks
Return conventions vary for missing optional ops: some wrappers return success or zero while others return `-EINVAL`, so callers must know which features are mandatory. BAR validation rejects invalid size, fixed-size mismatches, unsupported submaps, and impossible 64-bit placements, but callers can still leak resources if they do not unwind after partial setup. `function_num_map` is limited by `BITS_PER_LONG`, and max-functions validation is separate. Event callbacks are invoked while list locks are held, so callback behavior must avoid lock inversions.

## Test/Build Signals
Build signals include exported symbol availability for EPF drivers and EPC hardware drivers. Runtime signals include `/sys/class/pci_epc` device creation, controller configfs group creation, successful EPF bind through configfs, expected calls to controller ops, link/init callbacks reaching EPF drivers, and clean `pci_epc_destroy()` removal.
