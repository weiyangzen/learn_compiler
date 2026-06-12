# Research: sources/linux/drivers/iio/pressure/st_pressure_buffer.c

## Purpose
This file implements triggered-buffer support for ST pressure sensors using the shared ST sensors helper layer.

## Important APIs/Data Structures
`st_press_trig_set_state()` toggles data-ready IRQ routing through `st_sensors_set_dataready_irq()`. `st_press_buffer_setup_ops` enables the sensor after buffer enable and disables it before buffer disable. `st_press_allocate_ring()` installs a devm triggered buffer using `st_sensors_trigger_handler()`.

## Control Flow
When buffering is enabled, postenable powers/enables sampling via `st_sensors_set_enable(indio_dev, true)`. Predisable turns sampling off. Trigger state changes control the shared ST data-ready interrupt path.

## Dependencies
The file depends on IIO buffer, trigger, and triggered-buffer APIs plus `linux/iio/common/st_sensors.h` and `st_pressure.h`.

## Integration Points
`st_pressure_core.c` calls `st_press_allocate_ring()` during common probe and uses `ST_PRESS_TRIGGER_SET_STATE` in trigger ops. The actual sample extraction is delegated to the common ST sensors trigger handler.

## Risks
Correct behavior depends on each sensor's `drdy_irq` settings from `st_pressure_core.c`. If buffer enable fails after the sensor is enabled, cleanup is handled by IIO setup paths and common helpers.

## Test/Build Signals
Build with `CONFIG_IIO_BUFFER` and `CONFIG_IIO_TRIGGERED_BUFFER`. Runtime tests should cover buffer enable/disable, data-ready trigger enable/disable, and sample delivery for at least one ST pressure sensor variant.

