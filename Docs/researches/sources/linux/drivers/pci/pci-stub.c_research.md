# Research: sources/linux/drivers/pci/pci-stub.c

## Purpose

This file implements a simple PCI stub driver used to reserve devices, commonly for assignment to virtual machines or to keep another functional driver from binding.

## Important APIs/Data Structures

- `ids` is a module parameter containing comma-separated dynamic PCI IDs.
- `stub_driver` is a PCI driver with no static ID table and `driver_managed_dma = true`.
- `pci_stub_probe()` logs that a matched device was claimed.
- `pci_stub_init()` registers the driver and parses initial IDs into dynamic IDs.
- `pci_stub_exit()` unregisters the driver.

## Control Flow

Module initialization registers `pci-stub` first. If the `ids` parameter is nonempty, it splits entries by comma, parses vendor/device and optional subvendor/subdevice/class/class-mask fields, and calls `pci_add_dynid()` for each valid ID. The PCI core then matches devices through dynamic IDs and calls the no-op probe.

## Dependencies

The file depends on PCI driver registration, dynamic ID support from `pci-driver.c`, module parameters, and standard PCI match fields.

## Integration Points

Users can add IDs through the module parameter or through the PCI driver's `new_id` sysfs interface, then unbind a device from its current driver and bind it to `pci-stub`.

## Risks

The driver intentionally does not initialize, quiesce, or reset devices. Binding active devices without first ensuring they are safe for reservation can leave hardware in a state determined by prior firmware or driver activity. Invalid ID strings are skipped with warnings rather than failing the whole module load.

## Test/Build Signals

- Build signal: module registers as `pci-stub`.
- Init signal: valid `ids=` entries produce "add" log messages and dynamic IDs.
- Probe signal: matched devices log "claimed by stub" and show `pci-stub` as their driver.
