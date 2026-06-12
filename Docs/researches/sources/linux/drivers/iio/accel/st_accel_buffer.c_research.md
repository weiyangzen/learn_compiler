# Research: sources/linux/drivers/iio/accel/st_accel_buffer.c

## Purpose

This file implements the optional buffered acquisition support for the ST accelerometer common driver. It wires IIO triggered buffers to the ST common sensor helpers and manages axis-enable and power state around buffer activation.

## Important APIs/Data Structures

- `st_accel_trig_set_state()` is the trigger state callback exported through `st_accel.h`; it enables or disables the sensor data-ready IRQ via `st_sensors_set_dataready_irq()`.
- `st_accel_buffer_postenable()` programs the active scan-mask axes and powers the sensor on.
- `st_accel_buffer_predisable()` powers the sensor off and restores all-axis enable.
- `st_accel_buffer_setup_ops` supplies the postenable and predisable callbacks to IIO.
- `st_accel_allocate_ring()` calls `devm_iio_triggered_buffer_setup()` with `st_sensors_trigger_handler`.

## Control Flow

- When an IIO buffer is enabled, `postenable` first narrows enabled axes to `active_scan_mask[0]`, then enables the sensor.
- If enabling the sensor fails after axis changes, the error path restores all axes before returning.
- When the buffer is disabled, `predisable` disables the sensor and then restores the default all-axis mask.
- Trigger events are handled by the common ST trigger handler rather than local per-axis read logic.

## Dependencies

- IIO buffer, trigger, and triggered-buffer APIs.
- ST common helpers for data-ready IRQ control, axis selection, power enable, and trigger data collection.
- The accelerometer declarations from `st_accel.h`.

## Integration Points

- Called from `st_accel_common_probe()` in the core file when buffer support is built.
- Trigger ops in the core point at `st_accel_trig_set_state()` through `ST_ACCEL_TRIGGER_SET_STATE`.
- The actual sample layout comes from the common core's channel table and the ST common trigger handler.

## Risks

- The code assumes `active_scan_mask[0]` maps cleanly to the hardware axis-enable mask used by ST sensors.
- Failure during buffer enable must restore axis state; missing that rollback leaves direct reads with a reduced axis mask.
- The parent device is used for devm buffer setup, so device lifetime must match the bus front end's parent relationship.

## Test/Build Signals

- Build signal: this file is relevant only when IIO buffer support is enabled.
- Probe signal: `st_accel_allocate_ring()` returns success during common probe.
- Runtime signal: enabling a buffer powers the device and limits axes to the active scan mask; disabling powers down and restores all axes.
- Interrupt signal: data-ready trigger enable/disable should call into the common ST IRQ programming without errors.
