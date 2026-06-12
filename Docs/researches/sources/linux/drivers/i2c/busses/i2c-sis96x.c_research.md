# Research: sources/linux/drivers/i2c/busses/i2c-sis96x.c

## Purpose
This file implements SMBus support for SiS96x south bridges using PCI BAR I/O ports. The comments note that register definitions are based on SiS630 and that detection relies on external PCI quirks for many machines.

## Important APIs/Data Structures
Global state includes `sis96x_smbus_base`, a static adapter, and the PCI driver. Register constants describe the SMBus I/O window. `smbus_algorithm` exposes `.smbus_xfer` and functionality for quick, byte, byte-data, word-data, and process-call operations.

## Control Flow
Probe enforces a single-device instance, validates the PCI class as serial SMBus, reads BAR0 as the SMBus base, checks ACPI resource conflicts, reserves the I/O region, initializes adapter parent/name, and registers the adapter. `sis96x_access()` writes address, command, and data registers according to requested SMBus size, then calls `sis96x_transaction()`. The transaction helper kills a busy host if needed, configures clock/timeout bits, clears sticky status, starts the transaction, polls for completion, maps timeout/device-error/collision to Linux errors, and clears status. Remove unregisters the adapter and releases the region.

## Dependencies
The driver depends on PCI, ACPI resource conflict checking, I/O port accessors, the Linux I2C SMBus core, delays, and module PCI registration. It has no IRQs, runtime PM, DMA, or firmware timing parser.

## Integration Points
The PCI table matches `PCI_DEVICE_ID_SI_SMBUS`. The adapter is HWMON-class and named with the BAR-derived base address. The driver is explicitly singleton and rejects a second detected device.

## Risks
The driver is marked beta in comments and depends on chipset quirks outside this file for detection. The hardware interface has no block transfer implementation. Busy-host reset and collision handling are coarse; collision returns `-EIO`. Polling uses a fixed 500 ms loop. If ACPI owns the resource, probe fails to avoid conflict.

## Test/Build Signals
Build registration is `module_pci_driver(sis96x_driver)` and `MODULE_DEVICE_TABLE(pci, sis96x_ids)`. Tests should cover wrong PCI class rejection, missing BAR, ACPI conflict, singleton behavior, all supported SMBus sizes, unsupported block rejection, busy-host kill path, timeout, device error, collision, and remove cleanup.
