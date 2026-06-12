# Research: sources/linux/drivers/vfio/pci/pds/vfio_dev.c

## Purpose
This file defines the PDS VFIO device operations and wraps generic VFIO PCI core behavior with PDS live migration and dirty logging support.

## Important APIs/Data Structures
- Helper accessors convert `struct pds_vfio_pci_device` to `struct pci_dev`, `struct device`, and drvdata.
- `pds_vfio_reset()` releases save/restore files, disables dirty logging for error state, and sets migration state.
- `pds_vfio_lm_ops` exposes migration set/get/data-size.
- `pds_vfio_log_ops` exposes dirty logging start/stop/read-and-clear.
- `pds_vfio_ops` is the exported `vfio_device_ops` table.

## Control Flow
Init validates the PCI device is a VF, calls `vfio_pci_core_init_dev()`, records VF id, initializes `state_mutex`, and installs migration/log ops. Open enables the VFIO PCI core device, sets migration state to `RUNNING`, and finishes enable. `pds_vfio_set_device_state()` locks state, repeatedly asks VFIO core for the next migration arc, calls `pds_vfio_step_device_state_locked()`, updates state, and returns migration files when an arc exposes one. Close releases active files, disables dirty logging, unlocks, then closes VFIO PCI core.

## Dependencies
The file depends on VFIO/VFIO PCI core, IOMMUFD physical bind/attach hooks, local live-migration and dirty-logging implementations, and PCI SR-IOV VF id helpers.

## Integration Points
`pci_drv.c` calls `pds_vfio_ops_info()` for `vfio_alloc_device()` and uses drvdata helpers during remove/reset. `lm.c` and `dirty.c` supply the migration and log operations installed here.

## Risks
State transitions intentionally stop running once state is `VFIO_DEVICE_STATE_ERROR`, because VFIO reset is the only exit. Any caller that returns a file before reaching the requested final state triggers a WARN and `-EINVAL`. Close must be serialized with logging and migration file cleanup.

## Test/Build Signals
Runtime signals include successful VF-only init, open/close, state transition sequences through stop-copy/resuming/P2P, correct data-size reporting, log ops registration, and reset/error cleanup.
