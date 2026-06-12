# Research: sources/linux/drivers/i2c/busses/i2c-robotfuzz-osif.c

## Purpose
This file implements an I2C adapter over the RobotFuzz OSIF USB device. It translates I2C messages into vendor-specific USB control transfers and exposes the USB device as a Linux I2C bus.

## Important APIs/Data Structures
`struct osif_priv` stores the USB device/interface, embedded `i2c_adapter`, and last status byte. `osif_usb_read()` and `osif_usb_write()` wrap vendor control messages. `osif_algorithm` supplies `.xfer` and `.functionality`. `osif_quirks` prevents invalid zero-length USB reads through `I2C_AQ_NO_ZERO_LEN_READ`.

## Control Flow
USB probe allocates private state, records the USB device/interface, initializes adapter fields and name, programs the bit rate with `OSIFI2C_SET_BIT_RATE`, registers the adapter, and logs firmware version information. `osif_xfer()` iterates each I2C message, performs either `OSIFI2C_READ` or `OSIFI2C_WRITE`, sends `OSIFI2C_STOP` after each message, then reads `OSIFI2C_STATUS`. Any short USB control transfer, STOP failure, status read failure, or non-ACK status maps to `-EREMOTEIO`. Disconnect unregisters the adapter and clears interface data.

## Dependencies
The driver depends on the USB core, the Linux I2C core, devm allocation, and USB control transfer helpers. It does not use MMIO, IRQs, runtime PM, or firmware timing parsing.

## Integration Points
The USB ID table binds vendor `0x1964` and product `0x0001`. The adapter is classed as `I2C_CLASS_HWMON`, advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`, and is registered with `i2c_add_adapter()`.

## Risks
Each message unconditionally sends STOP, so combined I2C transactions requiring repeated START are not preserved. Error reporting is coarse because USB short transfers and target NAKs mostly become `-EREMOTEIO`. Probe calls `i2c_add_adapter()` without checking its return value. The bit-rate calculation is fixed to a hard-coded divisor/prescale for 100 kHz.

## Test/Build Signals
Build registration is through `module_usb_driver(osif_driver)` and `MODULE_DEVICE_TABLE(usb, osif_table)`. Runtime signals include errors for failed read/write/STOP/status operations and an info log with device version. Tests should cover USB probe/disconnect, read and write messages, status NAK handling, zero-length read rejection, and behavior for multi-message transfers requiring repeated START.
