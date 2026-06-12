# Research: sources/linux/drivers/misc/lis3lv02d/lis3lv02d_spi.c

## Purpose

This file is the SPI transport glue for the LIS3LV02D accelerometer core. It configures SPI mode, provides byte read/write callbacks, handles optional device-tree parsing, and delegates sensor lifecycle and userspace interfaces to the common core.

## Important APIs/Data Structures

- `lis3_spi_read()` uses `spi_w8r8()` with the LIS3 read bit set.
- `lis3_spi_write()` sends register/value pairs with `spi_write()`.
- `lis3_spi_init()` enables power and X/Y/Z axes in `CTRL_REG1`.
- `lis302dl_spi_probe()` configures SPI `bits_per_word` and `SPI_MODE_0`, fills `lis3_dev`, and calls `lis3lv02d_init_device()`.
- `lis302dl_spi_remove()` disables joystick/freefall, powers off the sensor, and removes core sysfs/PM state.
- OF matching supports `"st,lis302dl-spi"`; module alias is `"spi:lis3lv02d_spi"`.

## Control Flow

- Probe sets bus format, calls `spi_setup()`, populates the global core object with SPI callbacks, IRQ, normal axis mapping, and platform data, optionally parses OF data, stores driver data, and initializes the shared core.
- Core init performs variant detection, sysfs/input registration, optional IRQ setup, and power handling.
- System suspend powers off devices that are not configured as wakeup sources; resume powers them back on.
- Remove uses the common core to tear down input/misc/sysfs surfaces and power off the chip.

## Dependencies

- SPI core, PM sleep helpers, OF matching, input headers, interrupt support, and the common `lis3lv02d` exported APIs.
- Unlike I2C, this glue does not provide block reads or regulator control.

## Integration Points

- Binds to SPI devices created by board data or OF.
- Platform data or OF configures optional click/freefall/wakeup behavior consumed by the core.
- Userspace-facing behavior is provided entirely through the common core.

## Risks

- The global `lis3_dev` prevents multiple SPI accelerometers from operating independently.
- Read errors are mapped to `-EINVAL`, losing the original SPI error code.
- The SPI path always initializes as `SPI_MODE_0` and 8 bits per word, which must match board wiring.
- No runtime PM device is assigned in this transport, so sysfs power scheduling paths are less effective than on I2C.

## Test/Build Signals

- Build signal: `CONFIG_SENSORS_LIS3_SPI` with SPI master and input support.
- Probe signal: `spi_setup()` succeeds, `WHO_AM_I` is read by the core, and faux sysfs/input devices appear.
- Runtime signal: axis reads and self-test work through byte SPI operations.
- PM signal: suspend/resume toggles sensor power unless wakeup flags are present.
