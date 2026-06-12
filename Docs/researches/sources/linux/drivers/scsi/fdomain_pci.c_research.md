# Research: sources/linux/drivers/scsi/fdomain_pci.c

## Purpose

`fdomain_pci.c` is the PCI front end for the Future Domain TMC-3260 SCSI driver. It matches the supported PCI device ID, enables the PCI device, reserves its BARs, validates BAR0, creates the shared Future Domain SCSI host, and releases resources on removal.

## Important APIs/Data Structures

- `fdomain_pci_probe()` implements PCI probe and resource setup.
- `fdomain_pci_remove()` destroys the host and releases PCI resources.
- `fdomain_pci_table` matches `PCI_VENDOR_ID_FD` and `PCI_DEVICE_ID_FD_36C70`.
- `fdomain_pci_driver` registers name, ID table, probe/remove callbacks, and PM ops.
- `module_pci_driver()` supplies module init/exit glue.

## Control Flow

Probe enables the PCI function, requests all regions, rejects devices with zero-length BAR0, and calls `fdomain_create()` with BAR0 start, `pdev->irq`, SCSI ID 7, and the PCI device parent. On success it stores the returned `Scsi_Host` in PCI driver data. On failure it releases regions and disables the device in reverse order. Remove fetches the host, calls `fdomain_destroy()`, releases regions, and disables the PCI device.

## Dependencies

The file depends on kernel module and PCI driver APIs, PCI resource helpers, shared Future Domain definitions from `fdomain.h`, and the common driver core exported from `fdomain.c`.

## Integration Points

- The common core handles chip identification, IRQ request, SCSI host registration, command execution, and teardown.
- `FDOMAIN_PM_OPS` connects PCI suspend/resume behavior to the shared resume reset when enabled.
- The PCI device table exports module aliases for supported Future Domain PCI hardware.

## Risks

- The driver assumes BAR0 is an I/O base suitable for `fdomain_create()`; it validates only nonzero resource length.
- It does not call `pci_set_master()`, consistent with PIO behavior in the shared core but important if DMA assumptions are introduced later.
- Failure paths must preserve the enable/request/release/disable order.
- IRQ sharing is selected later by the common core based on `dev_is_pci(dev)`.

## Test/Build Signals

- Build success confirms PCI ID constants and shared `fdomain` symbols resolve.
- Probe signals include successful `pci_enable_device()`, region reservation, common core adapter print, `scsi_add_host()`, and SCSI scan.
- Removal should free IRQ via the common core, release regions, and disable the PCI device without pending work.
