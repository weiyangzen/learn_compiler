# Research: sources/linux/drivers/i2c/busses/i2c-amd-asf-plat.c

## Purpose
This platform driver supports AMD ASF, an SMBus controller with Alert Standard Format behavior. It can issue SMBus write-block style transfers and register as an I2C slave target for ASF/DASH-related traffic.

## Important APIs/Data Structures
`struct amd_asf_dev` embeds an `i2c_adapter`, EOI MMIO pointer, optional target client, delayed work item, SB800 MMIO configuration, and I/O resource. `amd_asf_smbus_algorithm` implements `.xfer`, `.reg_target`, `.unreg_target`, and `.functionality`.

## Control Flow
`amd_asf_probe()` obtains I/O and EOI resources, maps EOI memory, creates autocancel delayed work, requests a shared IRQ, fills the adapter, and registers it with `devm_i2c_add_adapter()`. `amd_asf_xfer()` rejects reads and oversized messages, switches the ASF controller to master mode using PIIX4/SB800 helpers, performs `amd_asf_access()`, then restores target setup. IRQ handling distinguishes target interrupts from controller interrupts, schedules delayed target processing, and writes EOI.

## Dependencies
The driver depends on `i2c-piix4.h` helpers, PIIX4 SMBus namespace import, platform resources, ACPI ID `AMDI001A`, I/O port access, MMIO, delayed work, IRQs, and I2C slave support. Kconfig depends on `I2C_PIIX4` and selects `I2C_SLAVE`.

## Integration Points
The driver integrates with the PIIX4/SB800 SMBus region lock and port selection helpers. Slave target events are delivered through `i2c_slave_event()`.

## Risks
Master transfers temporarily disable target listening and switch shared SB800 resources, so cleanup ordering is important. Target processing accepts a hardware-reported length up to 72 bytes; malformed status sets a full-bank command and returns early. Reads are unsupported.

## Test/Build Signals
Build with `CONFIG_I2C_AMD_ASF` and PIIX4 support. Runtime signals include ACPI platform probe, adapter name `AMD ASF adapter`, successful target registration, write-block transfers, IRQ delivery with EOI, delayed target write events, and SB800 region request/release balance.
