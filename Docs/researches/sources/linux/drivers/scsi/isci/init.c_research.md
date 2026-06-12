# Research: sources/linux/drivers/scsi/isci/init.c

## Purpose

`init.c` is the PCI, module, SCSI host, and libsas registration layer for the ISCI driver. It declares supported Intel PCI IDs, module parameters, SCSI host template, libsas transport callbacks, host allocation, interrupt setup, firmware/OEM parameter loading, probe/remove, suspend/resume, and module init/exit.

## Important APIs and Data Structures

The file defines module parameters for task timeout, SSP/STP occupancy and inactivity timeouts, PHY generation, concurrent spin-up, and cable-selection override. `isci_sht` configures the SCSI host template with libsas defaults, scan callbacks, queue depth, scatter-gather support, error handling, sysfs groups, and DIF/DIX support. `isci_transport_ops` maps libsas operations to ISCI port, device, task, ATA, PHY, nexus, and GPIO callbacks.

PCI state is stored in `struct isci_pci_info` from `host.h`. Host allocation is performed by `isci_host_alloc`, which initializes locks, wait queues, tasklet, SAS host metadata, OEM/user parameters, ports, PHYs, remote devices, SCSI host limits, protection settings, and libsas registration.

## Control Flow

Module load calls `isci_init`, attaches a libsas transport template, and registers `isci_pci_driver`. Probe logs the silicon revision, allocates PCI driver data, obtains OEM SAS parameters from EFI, option ROM, or firmware with fallback defaults, initializes PCI BARs and DMA mask, allocates one or two controllers based on BAR sizes, sets up interrupts, and starts SCSI scans.

Interrupt setup first requests exact MSI-X vector counts: two per controller, with even vectors for normal completions and odd vectors for errors. If MSI-X allocation or request fails, it frees partial setup and falls back to shared INTx for each host.

Remove waits for any pending host start, unregisters libsas/SCSI state, and deinitializes hardware. Suspend suspends libsas and deinitializes hosts without normal domain removal. Resume prepares libsas, reinitializes hardware, starts each host, waits for start completion, and resumes libsas.

## Dependencies

This file depends on Linux PCI managed resource APIs, DMA mask setup, IRQ vector allocation, firmware and EFI services, SCSI host allocation/registration, libsas transport registration, SAS ATA attributes, tasklet setup, and module infrastructure.

Internal dependencies include `host.h` for host lifecycle and interrupt handlers, `task.h` for task-management callbacks, `probe_roms.h` for OEM parameter sources, `phy.h` through host declarations for PHY control, and constants from `isci.h`.

## Integration Points

SCSI integration occurs through `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, host sysfs attribute `isci_id`, device attribute groups, and SCSI protection capability setup. Libsas integration occurs through `sas_domain_attach_transport`, `sas_register_ha`, `sas_unregister_ha`, suspend/resume hooks, and the transport callback table.

PCI integration is through `isci_id_table`, `isci_pci_driver`, managed BAR mapping, bus mastering, DMA mask selection, and IRQ registration. Firmware integration is through EFI/oprom/firmware OEM parameter loading and validation before host construction.

## Risks

Probe has several staged resources: OEM data, PCI enable/map, host allocation, interrupt setup, SCSI host registration, and SAS HA registration. Error paths must unregister only initialized hosts and respect devm-managed allocations.

MSI-X fallback shares one INTx vector across hosts. Interrupt handlers and host pointers must remain valid for all requested IRQs, especially on partial MSI-X setup failure.

OEM/user parameter validation directly affects PHY speed, SAS addresses, port mode, spin-up policy, SSC, and cable configuration. Falling back to defaults enables operation but may produce duplicate/default SAS addresses or suboptimal port wiring if platform data is missing.

## Test and Build Signals

Build signals include valid module parameter declarations, PCI ID table registration, SCSI host template fields matching the kernel version, libsas callback prototypes, and PM callback compilation under `CONFIG_PM_SLEEP`.

Runtime signals include module load printing driver version, PCI probe for listed device IDs, successful OEM parameter source logging or fallback warnings, BAR mapping and DMA mask setup, MSI-X or INTx IRQ setup, SCSI scan completion after host start, `isci_id` sysfs output, clean remove, and suspend/resume without stale timers or IRQ activity.
