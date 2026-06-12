# Research: sources/linux/drivers/edac/edac_pci.c

## Purpose
This file implements the EDAC PCI-side controller registry. It allocates `edac_pci_ctl_info` objects, tracks them in a global ordered list, exposes add/remove helpers for PCI EDAC drivers, and schedules periodic polling when a controller operates in poll mode instead of interrupt mode.

## Important APIs/Data Structures
- `struct edac_pci_ctl_info`: defined in `edac_pci.h`, carries controller identity, callbacks, counters, work item, and sysfs state.
- Allocation/lifecycle: `edac_pci_alloc_ctl_info()`, `edac_pci_free_ctl_info()`, `edac_pci_alloc_index()`.
- Registration: `edac_pci_add_device()`, `edac_pci_del_device()`.
- Generic parity controller helpers: `edac_pci_create_generic_ctl()` and `edac_pci_release_generic_ctl()`.
- Global state: `edac_pci_list`, `edac_pci_ctls_mutex`, and atomic `pci_indexes`.

## Control Flow
Drivers allocate a control object, fill device metadata and optional `edac_check`, then call `edac_pci_add_device()`. Registration assigns an index, inserts into the global list, creates sysfs state, and either starts delayed polling work or marks the controller interrupt-driven. The workqueue callback `edac_pci_workq_function()` rechecks policy, invokes the driver callback if parity checking is enabled, computes the next interval, and requeues itself. Removal marks the controller offline, removes it from the RCU-protected list, stops polling work, and returns the detached object to the caller for final free/sysfs release.

## Dependencies
- Linux list, mutex, atomic, workqueue, timer, and PCI infrastructure.
- Internal EDAC APIs from `edac_pci.h` and `edac_module.h`.
- Sysfs creation/removal from `edac_pci_sysfs.c`.

## Integration Points
- Used by chipset drivers that want generic PCI parity handling, including the Intel memory-controller drivers in this subset.
- Depends on EDAC core workqueue services from `edac_module.h`.
- Shares policy knobs with `edac_pci_sysfs.c` via `edac_pci_get_check_errors()` and poll interval accessors.

## Risks
- Registration and removal rely on correct mutex/RCU ordering; misuse could race with NMI/list traversal.
- `edac_pci_free_ctl_info()` only removes sysfs and relies on kobject release to free memory, so lifetime assumptions are subtle.
- Generic controller indexing uses both a global atomic allocator and a separate static counter for the generic helper.

## Test/Build Signals
- Exported GPL symbols indicate this file is intended as reusable EDAC infrastructure.
- Poll vs interrupt behavior is build/runtime visible through `op_state`.
- No dedicated tests; confidence comes from successful module registration, sysfs creation, and periodic callback execution.
