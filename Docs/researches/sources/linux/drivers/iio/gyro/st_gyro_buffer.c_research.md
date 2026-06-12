# Research: sources/linux/drivers/iio/gyro/st_gyro_buffer.c

## Purpose
This file implements optional triggered-buffer setup for STMicroelectronics gyroscope drivers using the common ST sensors buffer helpers.

## Important APIs/Data Structures
- `st_gyro_trig_set_state()` enables or disables the ST sensor data-ready IRQ through `st_sensors_set_dataready_irq()`.
- `st_gyro_buffer_postenable()` enables the sensor and calls the common postenable helper.
- `st_gyro_buffer_predisable()` runs the common predisable helper and powers the sensor down.
- `st_gyro_allocate_ring()` calls `devm_iio_triggered_buffer_setup_ext()`.

## Control Flow
When buffer support is enabled, core probe calls `st_gyro_allocate_ring()`. Buffer postenable powers on the sensor before capture; predisable stops common buffer handling and powers the sensor off afterward. Trigger state changes are routed to the ST common data-ready IRQ helper.

## Dependencies
The file depends on IIO triggered-buffer support, `st_sensors` common buffer setup and data-ready helpers, and the local ST gyro state stored in `struct st_sensor_data`.

## Integration Points
The Makefile includes this object in `st_gyro` only under `CONFIG_IIO_BUFFER`. `st_gyro.h` exposes these functions to the core when buffer support is enabled.

## Risks
Power-on/off ordering is important around buffered capture. Trigger state changes must match board IRQ wiring and common ST sensor expectations. Non-buffered builds bypass this file entirely.

## Test/Build Signals
Build with `CONFIG_IIO_ST_GYRO_3AXIS=y` and `CONFIG_IIO_BUFFER=y` to include the file, and with buffer disabled to verify fallback stubs. Runtime signals include successful buffer setup, data-ready IRQ enablement, and timestamped buffered samples.
