# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_main.c

## Purpose
This file is the PCI PF driver entry point for NFP devices. It handles PCI enablement, CPP/NSP initialization, firmware discovery/loading/unloading, runtime symbol discovery, SR-IOV configuration, PF mailbox commands, netdev/app probe delegation, hwmon registration, shutdown, and module registration.

## Important APIs and Data Structures
- `nfp_pci_driver` is the PF `struct pci_driver`.
- `nfp_pci_probe()`, `nfp_pci_remove()`, and `nfp_pci_shutdown()` implement the PF lifecycle.
- `nfp_mbox_cmd()` executes PF mailbox commands using runtime symbols from `nfp_abi.h`.
- `nfp_net_fw_find()` and `nfp_fw_load()` select and load disk or stored firmware according to NSP policy.
- `nfp_pcie_sriov_configure()` enables/disables SR-IOV and dispatches app-specific VF setup.
- `nfp_flash_update_common()` writes firmware images through NSP.

## Control Flow
Probe enables the PCI device, sets DMA mask, reserves BARs, allocates devlink/PF state, creates a workqueue, opens CPP, initializes resources and hwinfo, waits for board readiness, initializes NSP and possibly loads firmware, opens MIP/runtime symbols, finds the PF mailbox, loads dump specs, reads VF limits, configures hwinfo hints, probes netdev/app state, and registers hwmon. Error handling unwinds in reverse order.

Firmware selection tries serial/interface-specific, PCI-name-specific, then media/model-derived filenames. Firmware loading honors hardware-policy keys controlling which interface loads firmware, reset behavior, and disk-vs-flash preference. Removal/shutdown disables hwmon, SR-IOV, netdevs, dumpspec/MIP/RTsym state, optional firmware, workqueue, CPP, devlink, PCI regions, and PCI device state.

## Dependencies
It depends on Linux PCI, firmware loader, devlink, module APIs, NFP core CPP/resource/hwinfo/MIP/RTsym/NSP APIs, and internal app/net/hwmon/devlink/shared-buffer declarations.

## Integration Points
`nfp_main.h` exposes PF helpers to devlink, hwmon, shared-buffer, app, and net code. `nfp_net_pci_probe()` and `nfp_net_pci_remove()` are delegated network-device setup/teardown points. Devlink is allocated with `nfp_devlink_ops`. VF support coordinates with `nfp_netvf_pci_driver`.

## Risks
Probe has many hardware-dependent stages and must unwind correctly. Firmware policy parsing and selection affect whether the driver loads disk firmware, stored firmware, or waits for a partner. `nfp_mbox_cmd()` requires devlink lock by convention and can timeout if firmware does not clear the command field. SR-IOV disable cannot deallocate assigned VFs.

## Test and Build Signals
Signals include PF module load/unload, firmware lookup/load logs, board-ready wait behavior, devlink registration, hwmon registration, SR-IOV enable/disable, mailbox command success/timeouts, flash update through devlink, and clean error unwinding under missing firmware or NSP failures.
