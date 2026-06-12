# Research: sources/linux/drivers/iio/chemical/sps30.h

## Purpose
This header defines the private interface between the SPS30 IIO core and its bus transports. It keeps the core bus-independent while allowing I2C and serdev implementations to supply transport-specific command operations.

## Important APIs/Data Structures
`struct sps30_ops` is the transport vtable: start/stop measurement, read measurements, reset, clean fan, read/write cleaning period, and show device info. `struct sps30_state` stores the common mutex, device pointer, measurement state, transport private pointer, and ops pointer. `sps30_probe()` is declared as the shared registration entry point.

## Control Flow
The header itself has no executable flow. Transports allocate their private state, fill an `sps30_ops` instance, and call `sps30_probe()`. The core then invokes the operations under its mutex during probe, reads, sysfs writes, trigger handling, and cleanup.

## Dependencies
It includes Linux types and expects users to include the appropriate kernel headers for `struct mutex` and `struct device` indirectly through implementation files.

## Integration Points
Both `sps30_i2c.c` and `sps30_serial.c` include this header. The exported probe symbol is namespaced by the C file, and the header forms the source-level contract for those imports.

## Risks
The `priv` pointer is specifically reserved for serdev state because `dev` driver data is used for the IIO device. Transport operations must obey core expectations about endianness, payload sizing, and sleeping context.

## Test/Build Signals
Build failures in transport files are the main signal for interface drift. Runtime signals are indirect: successful probe and measurement through both I2C and serial transports validate that the vtable contract still matches the core.
