# Research: sources/linux/drivers/iio/imu/kmx61.c

## Purpose

This file is a complete I2C IIO driver for the Kionix KMX61 six-axis accelerometer/magnetometer. It exposes separate accelerometer and magnetometer IIO devices, supports direct reads, configurable scale and sampling frequency, data-ready triggered buffers, any-motion events, and runtime/system power management.

## Important APIs/Data Structures

- `struct kmx61_data` stores the shared I2C client, lock, standby/power flags, ODR/range/wake configuration, two IIO devices, and three triggers.
- `kmx61_acc_channels[]` and `kmx61_mag_channels[]` define three-axis accelerometer and magnetometer channel layouts.
- `kmx61_set_mode()`, `kmx61_get_mode()`, `kmx61_set_odr()`, and `kmx61_set_scale()` encapsulate standby-sensitive register updates.
- `kmx61_read_raw()` and `kmx61_write_raw()` implement IIO raw, scale, and sampling-frequency ABI.
- `kmx61_read_event*()` and `kmx61_write_event*()` expose threshold and period controls for any-motion wake events.
- `kmx61_data_rdy_trigger_set_state()`, `kmx61_event_handler()`, and `kmx61_trigger_handler()` implement trigger/event IRQ behavior.

## Control Flow

- Probe allocates shared driver data, creates accelerometer and magnetometer IIO devices, verifies `WHO_AM_I`, initializes scale/ODR/wake defaults, optionally sets up IRQ-triggered buffers, enables runtime PM, and registers both IIO devices.
- Direct raw reads power the selected sensor, read the corresponding little-endian word register, sign-extend according to channel layout, then autosuspend the sensor.
- ODR and scale writes place both sensors in standby before changing shared hardware registers, then restore the previous operating mode.
- If an IRQ is present, a fast IRQ handler polls enabled data-ready triggers and wakes the threaded handler when any-motion events are enabled.
- The threaded event handler reads wake source registers, pushes per-axis rising/falling threshold events, resets interrupt status, and acknowledges the interrupt latch.
- Remove unregisters both IIO devices, disables PM, cleans buffers/triggers, and returns both sensors to standby.

## Dependencies

- I2C SMBus byte/word transactions.
- IIO core, sysfs attributes, events, triggers, buffers, and triggered-buffer helpers.
- Runtime PM and system sleep PM macros.
- The KMX61 interrupt line, when available, is shared by data-ready and any-motion sources.

## Integration Points

- Registers as an `i2c_driver` named `kmx61` with ID `kmx611021`.
- The accelerometer IIO device owns the any-motion event ABI and motion trigger; both accelerometer and magnetometer expose data-ready triggers.
- Runtime PM autosuspend keeps the chip in standby outside active reads, events, or buffers.
- Uses per-device trigger validation so accelerometer buffers accept accelerometer data-ready or motion triggers while magnetometer buffers accept only magnetometer data-ready.

## Risks

- Accelerometer and magnetometer share ODR and standby control, so mode transitions must stay serialized by `data->lock`.
- Several interrupt setup paths temporarily put both sensors into standby; failures before restore can leave hardware disabled.
- `kmx61_setup_new_data_interrupt()` clears global interrupt enable when disabling one source, which can affect other active interrupt users if state tracking is wrong.
- Event threshold and duration writes are blocked while events are enabled but are stored as raw register values without additional range validation.
- Buffer pushes use `iio_push_to_buffers()` without the pollfunc timestamp even though `iio_pollfunc_store_time` is configured.

## Test/Build Signals

- Build signal: module registration through `module_i2c_driver(kmx61_driver)`.
- Probe signal: `WHO_AM_I` must read `0x12`; failures abort registration.
- Runtime signal: raw reads should pair runtime resume/autosuspend and restore standby state.
- IRQ signal: enabling data-ready buffers should poll the matching trigger, while any-motion should emit IIO threshold events.
- PM signal: suspend should force standby and resume should restore saved accelerometer/magnetometer standby flags.
