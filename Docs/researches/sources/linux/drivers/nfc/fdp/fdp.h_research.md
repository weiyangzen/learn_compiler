# Research: sources/linux/drivers/nfc/fdp/fdp.h

## Purpose
This header defines the private contract between the Intel FDP NFC core and its I2C transport.

## Important APIs/Data Structures
`struct fdp_i2c_phy` stores the I2C client, power GPIO, associated NCI device, hard-fault state, and next I2C read size. The exported core APIs are `fdp_nci_probe` and `fdp_nci_remove`. Probe receives a PHY object, PHY ops, output NCI device pointer, transport headroom/tailroom, clock type/frequency, and optional firmware vendor-specific configuration.

## Control Flow
The header has no runtime flow. The transport allocates and initializes `struct fdp_i2c_phy`, then calls `fdp_nci_probe`; on device removal it calls `fdp_nci_remove`.

## Dependencies
The header includes NCI core definitions and GPIO consumer types. It also uses `struct i2c_client` by pointer, relying on transport compilation units to include I2C definitions.

## Integration Points
`fdp.c` consumes the PHY and ops to register an NCI device. `i2c.c` fills the PHY fields, implements the PHY ops, stores the NCI device pointer, and uses `hard_fault` and `next_read_size` during I2C IRQ processing.

## Risks
The core receives a concrete `struct fdp_i2c_phy` rather than an opaque transport pointer, so the current abstraction is I2C-specific despite using `nfc_phy_ops`. Changes to this structure affect both core and transport. `hard_fault` is an integer error latch and must be handled consistently by read/write paths.

## Test/Build Signals
Header compatibility is tested by compiling both `fdp.c` and `i2c.c`. Modular builds should verify that `fdp_nci_probe` and `fdp_nci_remove` export and resolve between core and I2C modules.
