# Research: sources/linux/drivers/i2c/busses/i2c-amd-mp2-plat.c

## Purpose
This ACPI platform driver creates I2C adapters for AMD MP2 buses described in firmware. It uses the MP2 PCI driver for mailbox communication and presents normal I2C transfers to the core.

## Important APIs/Data Structures
`struct amd_i2c_dev` embeds shared `struct amd_i2c_common`, the platform device, `i2c_adapter`, and command completion. `i2c_amd_algorithm` implements `.xfer` and `.functionality`. `amd_i2c_dev_quirks` caps read/write length to 4095 bytes.

## Control Flow
`i2c_amd_probe()` reads the ACPI UID as bus ID, finds the MP2 PCI device, allocates per-bus state, registers callbacks, determines bus speed from ACPI, enables the bus, and registers the adapter. `i2c_amd_xfer()` runtime-resumes the PCI device and sends each message through `i2c_amd_xfer_msg()`. Long messages map DMA buffers; short messages use MP2 C2P registers. Completion waits on `adap.timeout`, unmaps DMA when needed, asks the PCI side to process events, and returns message count or errno.

## Dependencies
The driver depends on ACPI ID `AMDI0011`, the MP2 PCI exported helpers, DMA mapping APIs, runtime PM wrappers, I2C core, and platform device infrastructure.

## Integration Points
It registers per-bus callbacks into `amd_mp2_dev.busses[]`, links the platform device to the PCI device, and delegates all hardware commands to `i2c-amd-mp2-pci.c`.

## Risks
Probe defers until the PCI device exists and assumes one MP2 PCI device. DMA buffers must be unmapped exactly once on completion or timeout. Remove locks the root adapter while disabling the bus and nulling `mp2_dev` to avoid transfers racing teardown.

## Test/Build Signals
Build with `CONFIG_I2C_AMD_MP2`. Runtime signals include ACPI UID parsing, adapter names `AMD MP2 i2c bus 0/1`, successful initial bus enable, transfer tests for <=32-byte inline and >32-byte DMA paths, timeout handling, and suspend/resume bus disable/enable.
