# Research: sources/linux/drivers/i2c/busses/i2c-amd-mp2.h

## Purpose
This header defines the shared command/event ABI and common structures for the AMD MP2 PCI communication driver and MP2 ACPI platform I2C adapter driver.

## Important APIs/Data Structures
It defines MP2 C2P/P2C register offsets, command enums, speed enums, memory type enums, response/status enums, `union i2c_cmd_base`, `union i2c_event`, `struct amd_i2c_common`, and `struct amd_mp2_dev`. It also declares the exported PCI-side helpers used by the platform driver.

## Control Flow
The header has no executable flow, but its bitfield layouts drive command construction and event parsing. Platform code fills `amd_i2c_common`, calls PCI helper functions, and receives completion through the `cmd_completion` callback. Runtime PM inline helpers wrap the PCI device.

## Dependencies
The header includes I2C, PCI, and runtime PM headers. Its structures are shared by `i2c-amd-mp2-pci.c` and `i2c-amd-mp2-plat.c`.

## Integration Points
The declared functions form the internal interface between the two MP2 objects built by `CONFIG_I2C_AMD_MP2`: bus enable/disable, read/write command submission, event processing, timeout cleanup, callback registration, and PCI device discovery.

## Risks
Changing bitfield sizes or enum values changes the hardware mailbox ABI. Because C bitfield layout is used for hardware command words, edits must preserve expected packing. `amd_mp2_dev.busses[2]` encodes the two-bus controller assumption.

## Test/Build Signals
Build both MP2 objects together. Runtime validation should cover every declared helper, bus IDs 0 and 1, supported speed mappings, inline versus DMA memory type selection, and event statuses for success and failure.
