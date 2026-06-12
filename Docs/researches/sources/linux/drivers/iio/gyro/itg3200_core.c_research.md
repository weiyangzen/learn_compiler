# Research: sources/linux/drivers/iio/gyro/itg3200_core.c

## Purpose
This file implements the I2C IIO core for the InvenSense ITG3200 three-axis gyroscope, with direct reads/writes, initialization, optional buffer integration, mount matrix, and PM hooks.

## Important APIs/Data Structures
- `itg3200_write_reg_8()` and `itg3200_read_reg_8()` provide exported local register helpers.
- `itg3200_read_raw()` and `itg3200_write_raw()` expose raw temp/gyro values, scale, offset, sampling frequency, and filter controls.
- `itg3200_channels[]` defines temperature and X/Y/Z angular velocity channels.
- Optional buffer/trigger functions are called when `CONFIG_IIO_BUFFER` is enabled.

## Control Flow
Probe allocates an IIO device, initializes per-device state from the I2C client, reads orientation, resets the chip, enables full-scale mode, registers optional buffer and trigger support, then registers the IIO device. Direct reads fetch signed 16-bit register values, while writes update divider/filter registers. Suspend/resume enter and exit low-power device state.

## Dependencies
The driver depends on I2C, IIO core, optional IIO triggered-buffer support, OF matching, and mount-matrix parsing. Buffer support is compiled from `itg3200_buffer.c` by the Makefile.

## Integration Points
Kconfig `ITG3200` builds the composite `itg3200` module. User space sees IIO angular velocity and temperature attributes plus mount-matrix extension info and optional buffered scans.

## Risks
Core and buffer files must agree on scan order and register layout. Reset and full-scale setup are required before meaningful readings. PM transitions must not race active buffered capture.

## Test/Build Signals
Build with `CONFIG_ITG3200` with and without `CONFIG_IIO_BUFFER`. Runtime signals include reset success, full-scale configuration, readable raw channels, writable sample/filter settings, optional trigger operation, and suspend/resume recovery.
