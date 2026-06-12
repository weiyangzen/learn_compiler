# Research: sources/linux/drivers/gpio/gpio-max7300.c

## Purpose
This I2C wrapper driver supports the Maxim MAX7300 GPIO expander by supplying bus-specific read/write operations to the shared MAX730x core.

## Important APIs/Data Structures
The file allocates a `struct max7301` from the shared SPI header/core contract and fills `read`, `write`, and `dev` fields. `max7300_i2c_read` and `max7300_i2c_write` use SMBus byte-data transactions.

## Control Flow
Probe checks `I2C_FUNC_SMBUS_BYTE_DATA`, allocates the shared state object, assigns I2C callbacks, and calls `__max730x_probe`. Remove calls `__max730x_remove`. Init uses `subsys_initcall` to register the I2C driver early; module exit unregisters it.

## Dependencies
It depends on I2C/SMBus support, the shared MAX730x definitions from `linux/spi/max7301.h`, and the implementation in `gpio-max730x.c`.

## Integration Points
The I2C device ID is `max7300`. All GPIO behavior is delegated to `__max730x_probe`, so this file integrates bus access with the generic MAX730x gpiochip implementation.

## Risks
SMBus byte-data support is mandatory. The use of `struct max7301` for an I2C MAX7300 is shared-core naming, so readers must not assume the struct is SPI-only. Remove powers down through the shared core but devm owns gpiochip registration.

## Test/Build Signals
Build signals are I2C driver registration and shared-core symbol linkage. Runtime tests should verify adapter capability rejection, SMBus register read/write behavior, successful shared probe, early init ordering, and remove-time power-down.
