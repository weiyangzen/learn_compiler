# Research: sources/linux/drivers/i2c/busses/i2c-acorn.c

## Purpose
This driver exposes the Acorn ARM IOC/IOMD I2C bus using the generic bit-banging algorithm. It is intended for machines where devices such as the PCF8583 RTC/static RAM sit on IOC control lines.

## Important APIs/Data Structures
`force_ones` tracks preserved IOC output bits plus current SCL/SDA output state. `ioc_setscl()`, `ioc_setsda()`, `ioc_getscl()`, and `ioc_getsda()` implement `struct i2c_algo_bit_data` callbacks. `ioc_data` supplies callbacks, `udelay = 80`, and `timeout = HZ`; `ioc_ops` is the numbered `i2c_adapter`.

## Control Flow
At module init, `i2c_ioc_init()` initializes SCL and SDA high in `force_ones`, then registers adapter number 0 with `i2c_bit_add_numbered_bus()`. Transfers are handled later by `i2c-algo-bit.c`, which calls back into the IOC setters and getters.

## Dependencies
The driver depends on the bit-banging algorithm, IOC hardware accessors from machine headers, and I/O register access. Its build symbol is `I2C_ACORN` in the busses Kconfig and Makefile.

## Integration Points
The driver is a direct consumer of `i2c_bit_add_numbered_bus()`. It bridges architecture-specific IOC control bits to the generic I2C core by registering an adapter named `ioc`.

## Risks
The driver preserves non-I2C `IOC_CONTROL` bits manually, so incorrect bit masking could disturb unrelated hardware outputs. It assumes adapter number 0 and has no module exit path in this file. Timing is fixed and may not suit altered hardware.

## Test/Build Signals
Build with `CONFIG_I2C_ACORN` and `CONFIG_I2C_ALGOBIT`. Runtime signals are successful adapter registration as `ioc`, stable high/low reads for SCL/SDA, and successful bit-banged transfers to known devices on the Acorn bus.
