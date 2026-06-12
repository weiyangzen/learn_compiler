# Research: sources/linux/drivers/net/ethernet/amd/pds_core/main.c

## Purpose
`main.c` is the module and PCI-driver entry point for `pds_core`. It owns PCI ID matching, BAR mapping, PF/VF probe and remove, SR-IOV configuration, devlink registration, health timer/workqueue setup, reset and PCI error callbacks, and module init/exit.

## Important APIs/Data Structures
Key local functions include `pdsc_probe()`, `pdsc_remove()`, `pdsc_init_pf()`, `pdsc_init_vf()`, `pdsc_sriov_configure()`, `pdsc_map_bars()`, `pdsc_unmap_bars()`, `pdsc_map_dbpage()`, `pdsc_reset_prepare()`, `pdsc_reset_done()`, `pdsc_pci_error_detected()`, `pdsc_pci_error_resume()`, `pdsc_get_pf_struct()`, `pdsc_init_module()`, and `pdsc_cleanup_module()`. Important objects are `pdsc_driver`, `pdsc_id_table`, `pdsc_dl_ops`, `pdsc_dl_vf_ops`, `pdsc_dl_params`, the firmware health reporter ops, and the global `pdsc_ida`.

## Control Flow
Module init validates the module name, creates debugfs, and registers the PCI driver. Probe allocates a devlink instance with PF or VF ops, initializes `struct pdsc`, assigns a unique ID, configures DMA mask, enables the PCI device, sets bus mastering, then dispatches to PF or VF init. PF init requests PCI regions, maps BAR0 registers and the doorbell BAR descriptor, creates a single-thread workqueue, initializes health work/reset work/timer/locks, marks firmware dead, performs `pdsc_setup()` and `pdsc_start()`, creates the firmware-control auxiliary device, registers devlink params and health reporter, registers devlink, and starts the watchdog timer. VF init finds the PF private data, registers VF devlink, stores the VF pointer in PF state, and creates the vDPA auxiliary device if supported.

Remove unregisters devlink first, then for VFs tears down PF-owned auxiliary state; for PFs it disables SR-IOV, removes auxiliary devices, stops timer/workqueue, marks stopping, stops and tears down core state, destroys locks, unmaps BARs, releases regions, disables PCI, frees IDA/debugfs/devlink resources.

Reset prepare stops health checks, marks firmware down, removes auxiliary devices, unmaps BARs, releases regions, and disables PCI. Reset done re-enables PCI, remaps PF resources, calls firmware-up recovery, restarts health checks, and recreates auxiliary devices.

## Dependencies
This file depends on all other `pds_core` files through `core.h`: setup/teardown from `core.c`, devcmd/BAR consumers from `dev.c`, devlink callbacks, auxbus helpers, debugfs helpers, and firmware health diagnosis. It also depends on PCI, SR-IOV, devlink, workqueue, timer, and DMA APIs.

## Integration Points
It binds the driver to Pensando/AMD core PF and vDPA VF PCI IDs. It provides `pdsc_get_pf_struct()` for VF/client lookup. It registers devlink ops, devlink params, the firmware health reporter, PCI error handlers, and SR-IOV callbacks.

## Risks
PF and VF lifecycles are tightly coupled through PF `vfs[]` state; VF probe assumes PF state is present. BAR mapping intentionally maps only the first memory BAR fully and records the doorbell BAR for range mappings, so resource ordering must match firmware ABI. Error paths must unwind workqueues, timers, devlink, regions, IRQ vectors, auxiliary devices, and debugfs in the right order. Reset callbacks interact with health recovery and auxiliary clients, making lock ordering and idempotent teardown important.

## Test/Build Signals
Build signals are PCI-driver registration and all cross-file symbols resolving. Runtime signals include successful PCI probe, BAR signature validation, devlink device registration, debugfs directory creation, AdminQ startup, auxiliary devices for PF/VFs, SR-IOV enable/disable behavior, watchdog health work, FLR/AER reset recovery, and clean module unload.
