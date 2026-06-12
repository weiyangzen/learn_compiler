# Research: sources/linux/drivers/i2c/busses/i2c-viapro.c

## Purpose
This file implements the VIA VT82C596/VIA Pro SMBus host driver for many legacy VIA southbridges. It exposes a single SMBus adapter backed by I/O port registers discovered from PCI configuration space.

## Important APIs and Data Structures
Global state includes `vt596_smba`, `SMBHSTCFG`, `vt596_pdev`, `vt596_adapter`, and `vt596_features`. `vt596_access()` implements SMBus quick, byte, byte data, word data, process call, block data, and optional I2C block data. `smbus_algorithm` provides `.smbus_xfer` and `.functionality`. Module parameters `force` and `force_addr` can enable or relocate the controller.

## Control Flow
`i2c_vt596_init()` registers a PCI driver. `vt596_probe()` finds the SMBus base address, checks ACPI and I/O region ownership, optionally enables or reprograms the controller, detects I2C block support from the PCI ID/revision, initializes the adapter name and parent, gets a PCI device reference, and registers the adapter. It deliberately returns `-ENODEV` after successful adapter registration so other drivers can bind the same PCI device. `vt596_access()` programs SMBus command/data/address registers, starts `vt596_transaction()`, then reads result data for read transactions.

## Dependencies
The driver depends on PCI config access, ACPI region checks, legacy I/O ports, the I2C/SMBus core, and a single-controller global model.

## Integration Points
It integrates with PCI device IDs for VIA southbridges, creates an `I2C_CLASS_HWMON` adapter, and cleans up manually in module exit because successful probe intentionally returns failure.

## Risks
`force` and `force_addr` are explicitly dangerous because they can enable or move firmware-unconfigured I/O regions. The driver uses global state and supports only one device. Returning `-ENODEV` after success is unusual and makes cleanup rely on module-exit state. I2C block support varies by chip and revision.

## Test and Build Signals
Build requires PCI, ACPI, I/O port, and I2C SMBus support. Runtime signals include base-address detection, region conflict handling, adapter registration despite PCI probe failure, SMBus timeout/collision/no-response errors, and correct cleanup on module unload.
