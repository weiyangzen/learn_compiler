# Research: sources/linux/drivers/vfio/pci/xe/main.c

## Purpose
This file implements `xe-vfio-pci`, a VFIO PCI driver variant for Intel Xe graphics devices that delegates ordinary PCI VFIO behavior to `vfio_pci_core` while adding SR-IOV VF live migration support. It handles VF FLR synchronization with the PF driver, migration state transitions, save/resume migration data files, and registration of supported Intel graphics VF device IDs.

## Important APIs/data structures
The driver-private `struct xe_vfio_pci_core_device` embeds `struct vfio_pci_core_device` and adds the backing `struct xe_device *`, PF-side VF id, migration state, reset serialization, and an active migration file pointer. `struct xe_vfio_pci_migration_file` wraps an anonymous inode file, a mutex, a back pointer to the VFIO device, and a disable flag. The VFIO integration is expressed through `struct vfio_device_ops xe_vfio_pci_ops` and `struct vfio_migration_ops xe_vfio_pci_migration_ops`; reset integration uses `struct pci_error_handlers xe_vfio_pci_err_handlers`.

## Control flow
Probe allocates a VFIO device, stores driver data, and registers through `vfio_pci_core_register_device()`. Device init initializes locks, identifies VFs, obtains the PF Xe device with `xe_sriov_vfio_get_pf()`, computes the PF VF index, and installs migration ops when supported. Open enables the core PCI device and starts in `VFIO_DEVICE_STATE_RUNNING`; close resets migration state and calls the core close path.

Migration requests enter through `xe_vfio_pci_set_device_state()`, which repeatedly asks `vfio_mig_get_next_state()` for legal intermediate states and applies each arc in `xe_vfio_set_state()`. RUNNING/P2P arcs call PF suspend/resume helpers. STOP_COPY allocates a read-only anonymous save file and enters stop-copy; RESUMING allocates a write-only resume file and enters resume-data mode. File operations forward reads and writes to Xe SR-IOV VFIO data helpers and are disabled before release/reset.

## Dependencies
The file depends on VFIO PCI core helpers, generic VFIO migration ABI, PCI driver infrastructure, anonymous inode files, Intel Xe SR-IOV VFIO hooks from `drm/intel/xe_sriov_vfio.h`, and Intel PCI ID macros. It also depends on VFIO iommufd physical bind/attach helpers through the device ops table.

## Integration points
The driver is a PCI driver named `xe-vfio-pci` with `driver_managed_dma = true`. It integrates with VFIO core via `vfio_alloc_device()`, core PCI VFIO via `vfio_pci_core_*`, migration feature ioctls via `mig_ops`, PCI AER/reset callbacks via `pci_error_handlers`, and PF-managed SR-IOV state through `xe_sriov_vfio_*` calls. The module device table uses Intel PTL, WCL, and BMG ID macro sets wrapped with `PCI_DRIVER_OVERRIDE_DEVICE_VFIO`.

## Risks
The most sensitive behavior is reset versus migration locking: reset-done can occur while higher VFIO layers hold locks, so the code defers cleanup through `deferred_reset` to avoid ABBA deadlock with `state_mutex` and mm locking. Migration file lifetime must be exact because user-visible FDs remain open while the device can be reset or closed. State transition failures call into PF error handling and can leave userspace in error paths. The migration implementation assumes the PF hooks correctly quiesce workloads and serialize VF state.

## Test/build signals
Build coverage requires the Xe SR-IOV VFIO headers and the VFIO PCI core configuration that builds this driver. Useful runtime signals include successful bind of a supported Intel VF to `xe-vfio-pci`, `VFIO_DEVICE_FEATURE_MIGRATION` reporting stop-copy/P2P, valid save/resume data FD behavior, FLR reset logs without timeout errors, and clean unbind while a migration FD is open.
