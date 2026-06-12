# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_trigger.c

## Purpose

This file implements trigger, interrupt, and FIFO enablement handling for the InvenSense MPU6050-family IIO driver. It turns the active IIO scan mask into FIFO sensor routing, manages runtime power while buffered capture is active, and dispatches data-ready plus wake-on-motion interrupts into IIO triggers or events.

## Important APIs/Data Structures

- `inv_scan_query_mpu6050()`, `inv_scan_query_mpu9x50()`, and `inv_scan_query()` map active scan channels to `chip_config.*_fifo_enable` flags and sensor bitmasks.
- `inv_mpu6050_prepare_fifo()` resets timestamp/FIFO state, programs `fifo_en`, toggles `user_ctrl`, and enables or disables the data-ready interrupt.
- `inv_mpu6050_set_enable()` is the trigger state transition path that powers the device, switches sensor engines, computes skipped samples, and calls FIFO setup.
- `inv_mpu6050_interrupt_timestamp()` captures an IRQ timestamp before the threaded handler runs.
- `inv_mpu6050_interrupt_handle()` acknowledges status where needed, pushes wake-on-motion events, and polls the IIO trigger for raw data-ready interrupts.
- `inv_mpu6050_probe_trigger()` allocates/registers the IIO trigger and requests the threaded IRQ.

## Control Flow

- When a trigger is enabled, scan-query logic records which gyro, accelerometer, temperature, and optional magnetometer FIFO paths are needed.
- Runtime PM resumes the device, unneeded engines are shut off, requested engines are enabled, magnetometer startup skip count is computed, and FIFO/data-ready IRQ routing is enabled.
- When disabled, FIFO enable flags are cleared, data-ready interrupt and FIFO output are disabled, `user_ctrl` is restored, and runtime autosuspend is requested.
- IRQ top-half records `it_timestamp`; the threaded handler either bypasses status reads on older MPU6000/6050 parts or reads `int_status` under `st->lock` for newer parts.
- Wake-on-motion bits push an accelerometer ROC event; raw data-ready sets the pollfunc timestamp and calls `iio_trigger_poll_nested(st->trig)`.

## Dependencies

- Shared MPU state, register definitions, and engine-control helpers from `inv_mpu_iio.h`.
- Regmap for device register access.
- Runtime PM for capture-scoped power management.
- IIO trigger, event, and timestamp helpers, including `inv_sensors_timestamp_reset()`.

## Integration Points

- Called by the MPU core probe path through `inv_mpu6050_probe_trigger()`.
- Supplies the trigger ops consumed by IIO triggered buffers elsewhere in the MPU driver.
- Depends on `st->chip_type`, `st->magn_disabled`, and the active scan mask selected by the IIO buffer layer.
- Wake-on-motion event delivery integrates with the accelerometer IIO event ABI.

## Risks

- Chip-specific interrupt behavior is special-cased; adding a new MPU variant with different status semantics can mis-ack interrupts or drop data-ready events.
- The magnetometer path assumes the first sample is invalid and sets one skipped sample only when magnetometer FIFO is enabled.
- Error handling during enable calls `pm_runtime_put_autosuspend()` but partial engine/FIFO programming may still leave hardware state to be recovered by later transitions.
- Trigger-only usage without an active scan mask forces temperature FIFO as a dummy path, which is subtle but required for standalone trigger operation.

## Test/Build Signals

- Build signal: references to `inv_mpu6050_prepare_fifo()` and `inv_mpu6050_probe_trigger()` must resolve from the MPU core objects.
- Runtime signal: enabling a buffer should program FIFO and produce nested IIO trigger polls on data-ready IRQs.
- Event signal: wake-on-motion should push `IIO_EV_TYPE_ROC` accelerometer events for supported chips when `wom_en` is set.
- Power signal: runtime PM get/put counts should balance across trigger enable/disable and error paths.
