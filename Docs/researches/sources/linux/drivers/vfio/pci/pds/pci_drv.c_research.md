# Research: sources/linux/drivers/vfio/pci/pds/pci_drv.c

## Purpose
This file registers the AMD/Pensando PDS VFIO PCI driver, handles probe/remove, registers with PDS core notifications, and resets migration state after device recovery or AER reset.

## Important APIs/Data Structures
- `pds_vfio_pci_driver` is the PCI driver with VFIO override match table and managed DMA.
- `pds_vfio_pci_table` matches Pensando vendor `0x1dd8`, device `0x1003` Ethernet VF.
- `pds_vfio_pci_notify_handler()` processes PDS core reset events.
- `pds_vfio_recovery()` marks migration state error when recovery interrupts active migration/logging.

## Control Flow
Probe allocates a `pds_vfio_pci_device`, stores the embedded `vfio_coredev` as drvdata, registers it with VFIO PCI core, registers as a PDS client, and subscribes to PDS notifications. Remove reverses notification, client, VFIO core, and device references. PDS reset notifications with state `1` call recovery; AER reset_done resets VFIO migration state to `RUNNING` and releases migration resources.

## Dependencies
The file depends on Linux PCI/module/VFIO headers, PDS core notify/client APIs, PDS admin queue definitions, and local VFIO device/command helpers.

## Integration Points
It bridges the PCI driver model to `vfio_dev.c` ops via `pds_vfio_ops_info()`. It also integrates with PDS PF/core infrastructure using `pdsc_register_notify()` and client registration commands.

## Risks
Recovery must not asynchronously move VFIO state except by forcing future operations to see error/reset behavior. Notification registration stores state in `pds_vfio->nb.notifier_call`; double registration/unregistration must remain guarded. Probe unwind must unregister in the reverse order to avoid dangling PDS clients or VFIO devices.

## Test/Build Signals
Runtime signals include successful probe on override-bound PDS VFs, client registration, notify registration, clean remove, PDS reset event handling, and AER reset_done restoring `RUNNING` without leaking migration files or dirty logging resources.
