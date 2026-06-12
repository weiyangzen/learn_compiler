# Research: sources/linux/include/linux/fsi.h

## Purpose
`fsi.h` defines the core FSI device and driver model interfaces for IBM Flexible Support Interface devices.

## Important APIs/Data Structures
`struct fsi_device` embeds `struct device` and records engine type, version, unit, slave pointer, address, and size. `struct fsi_device_id` and macros `FSI_DEVICE()` and `FSI_DEVICE_VERSIONED()` describe match tables. `struct fsi_driver` supplies probe/remove callbacks, generic driver, and id table. APIs include device read/write/peek, driver register/unregister, direct slave range claim/release/read/write, minor allocation/freeing, and `module_fsi_driver()`.

## Control Flow
An FSI driver registers, matches device IDs, probes a device, uses read/write helpers or slave APIs, and unregisters on module exit.

## Dependencies
It includes `linux/device.h` and relies on device-driver core types and container macros.

## Integration Points
FSI bus core, character-device minor management, OCC/SBEFIFO/SCOM clients, and module driver registration all integrate here.

## Risks
Direct slave range claims must be balanced and non-overlapping. Device address/size and engine version matching must be correct for hardware access safety.

## Test/Build Signals
FSI driver builds, module load/unload, probe/remove callbacks, read/write/peek transactions, and minor allocation tests exercise this header.
