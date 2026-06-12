# Research: sources/linux/drivers/i2c/busses/i2c-sis630.c

## Purpose
This file implements SMBus support for SiS630, SiS730, and compatible SiS964-style chipsets. It supports standard SMBus byte/word operations and block data transfers over legacy I/O ports.

## Important APIs/Data Structures
Global state includes the SMBus base address, module parameters `high_clock` and `force`, and a static HWMON-class adapter. The `supported` array identifies companion SiS devices. `smbus_algorithm` exposes `.smbus_xfer` and functionality including block data. Helper functions split transaction start, wait, and end so block transfers can span multiple 8-byte chunks.

## Control Flow
Probe calls `sis630_setup()`, which verifies supported hardware unless forced, enables ACPI in PCI config space, reads the ACPI base, derives the SMBus register offset, checks ACPI region conflicts, and reserves the I/O region. Adapter registration then names the bus by base address. `sis630_access()` writes address/command/data registers, maps Linux SMBus size to hardware size, and either calls `sis630_transaction()` or the specialized `sis630_block_data()`. Block writes fill the data window and wait every 8 bytes; block reads repeatedly wait, read the count and data window, and clear byte-done status. Remove unregisters the adapter and releases the I/O region.

## Dependencies
The driver depends on PCI config access, ACPI region checks, I/O port accessors, the I2C SMBus core, delays, and module parameters. It is not device-tree or interrupt driven.

## Integration Points
The PCI driver matches SiS ISA bridge/LPC IDs and the SiS964 ID defined locally. Adapter functionality includes quick, byte, byte-data, word-data, process-call, and block-data. `high_clock` changes host clock selection on SIS630/730, and `force` bypasses compatible-device detection.

## Risks
Global singleton state means only one adapter instance is supported. Clock control must be restored after transactions to avoid system hangs. Block transfer sequencing depends on clearing sticky byte-done status between chunks. Forced loading can touch unsupported hardware. Collision maps to `-EAGAIN`, which callers may retry, but hardware state after collision remains sensitive.

## Test/Build Signals
Build registration is `module_pci_driver(sis630_driver)` and `MODULE_DEVICE_TABLE(pci, sis630_ids)`. Tests should cover supported-device detection, forced detection, ACPI enable/base failure, high-clock save/restore, each SMBus transaction size, block read/write chunking, timeout, device error, collision, and remove cleanup.
