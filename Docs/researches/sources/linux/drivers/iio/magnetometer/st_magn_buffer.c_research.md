# Research: sources/linux/drivers/iio/magnetometer/st_magn_buffer.c

## Purpose
Provides buffered acquisition support for the shared ST magnetometer driver.

## Important APIs/Data Structures
`st_magn_trig_set_state()` maps IIO trigger enable/disable to `st_sensors_set_dataready_irq()`. `st_magn_buffer_setup_ops` supplies `postenable` and `predisable` callbacks that enable and disable the sensor around buffer use. `st_magn_allocate_ring()` installs a devm triggered buffer using `st_sensors_trigger_handler`.

## Control Flow
When a buffer is enabled, the IIO core calls `st_magn_buffer_postenable()`, turning the sensor on. Trigger state changes enable data-ready IRQ generation through the ST common helper. Before the buffer is disabled, `st_magn_buffer_predisable()` powers the sensor path down.

## Dependencies
Depends on IIO buffer/triggered-buffer APIs and the ST common sensor helpers.

## Integration Points
`st_magn_common_probe()` calls `st_magn_allocate_ring()`. Trigger ops in `st_magn_core.c` reference `st_magn_trig_set_state()` through the header macro.

## Risks
Correct operation assumes the ST common trigger handler understands the channel layout chosen in the settings table. Buffer enable/disable paths affect sensor power state, so direct reads racing with buffer state depend on common helper locking.

## Test/Build Signals
Requires `CONFIG_IIO_BUFFER`. Build should validate exported symbols resolve from the core. Runtime testing should enable a triggered buffer and confirm data-ready IRQs produce three-axis samples plus timestamp.
