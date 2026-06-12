# Research: sources/linux/drivers/input/misc/adxl34x.h

## Purpose
This header defines the private interface between the ADXL34x bus wrappers and the shared accelerometer core. It keeps I2C and SPI code small by centralizing all device behavior behind a bus-operations table.

## Important APIs and Data Structures
`struct adxl34x_bus_ops` contains the input bus type and callbacks for single-register read, block read, and single-register write. `adxl34x_probe()` creates the core device from those callbacks, an IRQ, and an optional FIFO-delay default.

The header also declares `adxl34x_pm` for bus driver power-management hooks and `adxl34x_groups` for sysfs attribute groups.

## Control Flow
There is no executable control flow in this header. The intended flow is: a bus driver probes a device, builds or selects an `adxl34x_bus_ops`, calls `adxl34x_probe()`, stores the returned `struct adxl34x`, and references `adxl34x_pm` and `adxl34x_groups` from its driver declaration.

## Dependencies
Only forward declarations are used for `struct device` and `struct adxl34x`; the header avoids importing bus-specific APIs. It uses standard integer and boolean types through included kernel headers in its users.

## Integration Points
The integration point is exactly the bus/core ABI for ADXL34x I2C and SPI modules. The public platform-data ABI is separate in `<linux/input/adxl34x.h>`.

## Risks
All transport errors must be expressed through the callback return values, but the core does not check every callback result. Bus wrappers must preserve the expected semantics: `read_block()` returns zero on success for the core's raw I2C/SPI implementations, while SMBus helpers may return a byte count that is nonnegative.

## Test and Build Signals
Header changes are validated by compiling `adxl34x.c`, `adxl34x-i2c.c`, and `adxl34x-spi.c` together. Mismatched callback signatures, missing exported declarations, or wrong constness will surface as compile-time failures in those files.
