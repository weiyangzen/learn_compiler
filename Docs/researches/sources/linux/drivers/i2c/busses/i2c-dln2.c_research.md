# Research: sources/linux/drivers/i2c/busses/i2c-dln2.c

## Purpose
This file implements the I2C function driver for Diolan DLN-2 devices exposed through the DLN-2 MFD transport. It converts Linux I2C messages into DLN-2 command packets for reads, writes, enable, and disable.

## Important APIs/Data Structures
`struct dln2_i2c` holds the platform device, adapter, DLN-2 port, and a shared transfer buffer sized for the maximum I2C payload plus headers. DLN-2 command IDs are built with `DLN2_I2C_CMD()`. Adapter quirks cap read and write length at 256 bytes. `dln2_i2c_usb_algorithm` supplies `.xfer = dln2_i2c_xfer`.

## Control Flow
`dln2_i2c_probe()` allocates state and buffer, reads port from platform data, fills adapter metadata including ACPI/OF references, enables the DLN-2 I2C port with `dln2_i2c_enable(true)`, and registers the adapter. `dln2_i2c_xfer()` loops through messages and dispatches each to `dln2_i2c_read()` or `dln2_i2c_write()`. Reads send a command with address and requested length, validate response length fields, and copy data. Writes pack address, zero memory-address fields, length, and payload, then expect the sent length back. Remove unregisters the adapter and disables the port.

## Dependencies
The driver depends on the DLN-2 MFD API (`dln2_transfer`, `dln2_transfer_tx`), platform device binding, ACPI helper, and I2C core. It is registered as platform driver `dln2-i2c`.

## Integration Points
It is a child function of the parent DLN-2 device, with `dln2_platform_data->port` selecting the I2C port. Adapter class is `I2C_CLASS_HWMON`, and quirks advertise DLN-2 packet-size constraints to I2C core clients.

## Risks
The DLN-2 command format does not preserve repeated-start semantics across combined messages; each message is issued as a separate device-level read or write command. Protocol validation relies on response byte counts and little-endian length fields. Shared buffer use is safe only because I2C core serializes adapter transfers.

## Test/Build Signals
Build requires DLN-2 MFD support and I2C. Runtime signals include port enable success, adapter registration, read response length validation, write-length agreement, and disable on removal or failed adapter registration.
